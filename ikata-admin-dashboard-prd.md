# IKATA Admin Dashboard – Product Requirements Document (v0.4 Draft)

**Project:** Pengembangan Sistem Informasi IKATA UPN Yogyakarta v2.0.0 – Admin Dashboard
**Author:** Galang Harindito · **Status:** Draft for review · **Companion to:** IKATA 2.0 Member Web App PRD v0.2.1

## 1. Overview

The IKATA Admin Dashboard is the back-office web app that operates the IKATA 2.0 member portal. The member PRD deliberately leaves the admin side out of scope and lists only what the web app needs from it (verification queue, news publishing, article approval, event approval, dues confirmation, ad campaigns, and so on). This document specifies that dashboard.

It is a sibling product to the member web app. Both share one backend and one database; the dashboard is a separate front-end with its own login, its own roles and its own audit trail. Admins never use the member portal to administer; members never see the dashboard.

**Scope of this version:**

- **A. Authentication and admin management:** initial Super Admin, login, logout, create role-based admins.
- **B. Member management:** verify, archive, view member detail.
- **C. Content management:** manage news and articles, and apply the same approve / edit / remove pattern to every other content feature of the user website.

Everything outside A, B and C (dues, event scoring, ads, library, and so on) is specified in section 4.3 (C3) and section 14. The prototype already shows these modules; the production build order follows section 10.

## 2. Goals and Non-Goals

**Goals**

- Give the Super Admin full control of who can administer, and with which permissions.
- Clear the member verification queue fast, with a reliable check of name and NIM against UPN data (admin SLA is a success metric in the member PRD).
- Let content admins publish, approve, edit and remove content without touching the database.
- Record every sensitive admin action in an audit log.
- Be simple enough that a volunteer committee member can use it with no training.

**Non-Goals (v0.2)**

- Any change to the member web app UI.
- Payment gateway, merchandise checkout, native mobile apps (same as member PRD).
- Public self-signup of admins. Admins are only created by the Super Admin.
- Analytics dashboards beyond simple counts (full reporting is Phase 3).

## 3. Users and Roles

| Role | Definition | Created by |
| --- | --- | --- |
| Super Admin | Owner of the system. Initial account is seeded at deployment. Can do everything, including creating admins and changing permissions. | Seed script |
| Admin (role-based) | Operates one or more areas through assigned permissions. | Super Admin |

**Suggested starter roles** (the Super Admin can edit them or create custom ones):

| Role | Typical permissions |
| --- | --- |
| Membership Admin | View members, verify / reject, archive / restore, view member detail |
| Content Admin | Create, edit, publish, remove news; approve, edit, remove articles; moderate comments |
| Events and Careers Admin | Events, jobs, final projects, scholarships (phase 2 of dashboard) |
| Finance Admin | Dues invoices and confirmation (phase 2 of dashboard) |
| Korwil Admin | Regional role; permissions assigned by the Super Admin (member PRD: Korwil affects permissions) |

A person has exactly one admin account and one or more roles. Permissions are the sum of the roles. A member account and an admin account are separate identities, even if the same person holds both.

## 4. Functional Requirements

Priority: **P0** = first release, **P1** = second release, **P2** = later.

### 4.1 A. Authentication and Admin Management

**Initial Super Admin**

- ADM-A1 (P0) The first Super Admin is created by a seed script or one-time CLI command at deployment (email from environment config; password set on first login). For the prototype and development a dummy Super Admin is seeded (for example superadmin@ikata.example) and must be disabled before production.
- ADM-A2 (P0) On first login the seeded Super Admin must change the temporary password and enrol the second factor (see AUTH-6).
- ADM-A3 (P0) There must always be at least one active Super Admin. The system blocks deleting, disabling or demoting the last one.
- ADM-A4 (P1) The Super Admin can promote another admin to Super Admin (more than one allowed, to avoid a single point of failure).

**Login and logout**

- AUTH-1 (P0) Login with email and password (consistent with the member portal).
- AUTH-2 (P0) Logout ends the session on the server and clears the cookie; the back button must not show protected pages afterwards.
- AUTH-3 (P0) Forgot password: email a single-use, time-limited reset link.
- AUTH-4 (P0) Rate-limit login and reset requests; lock the account for 15 minutes after 5 failed attempts and show a generic error that does not reveal whether the email exists.
- AUTH-5 (P0) Session expires after 30 minutes of inactivity (configurable); absolute lifetime 12 hours.
- AUTH-6 (P0) Two-factor authentication (TOTP) required for every admin, enrolled at first login.
- AUTH-7 (P0) Every login, failed login and logout is written to the audit log.

**Create new admin (role-based)**

- ADM-1 (P0) Super Admin creates an admin with: full name, email, one or more roles. The system emails an invitation link; the new admin sets their own password. The Super Admin never sees or sets the password.
- ADM-2 (P0) Invitation link expires after 48 hours; the Super Admin can resend or revoke it.
- ADM-3 (P0) Super Admin can edit an admin's roles, disable (suspend) an admin, re-enable, or force a password reset. Disabling ends all active sessions immediately.
- ADM-4 (P0) Admin list page with search, role filter and status (Invited, Active, Disabled).
- ADM-5 (P0) Role management: Super Admin creates, edits and deletes roles. A role is a named set of permissions picked from the permission matrix in section 5. A role that is still assigned to someone cannot be deleted.
- ADM-6 (Decided) No region scoping: a Korwil admin sees what any admin with the same permissions sees; the Super Admin assigns what each Korwil role can do.
- ADM-7 (P0) Admins cannot grant permissions they do not hold themselves, and only the Super Admin can manage admins and roles.
- ADM-8 (P0) An admin can edit their own name and change their own password but not their own roles.

**Acceptance criteria (A)**

- Given a fresh deployment, when the seed command runs, then exactly one Super Admin exists and can log in.
- Given an admin without the *Verify member* permission, when they call the verify endpoint directly, then the API returns 403 and the attempt is logged.
- Given an invited admin, when the link is older than 48 hours, then it is rejected and the Super Admin can resend.

### 4.2 B. Manage Members

Member lifecycle, extending the member PRD (Registered, Unverified, Verified):

**Registered (email verified) → Pending review → Verified**, with side states **Rejected** and **Archived**.

**1. Make member verified**

- MEM-1 (P0) Verification queue: lists members who completed email verification and are waiting for review, oldest first, with waiting time. Filters: angkatan, member type (Alumni / Student), date registered.
- MEM-2 (P0) The review screen shows what the member submitted (name, angkatan, NIM, email, study end date if any) next to a place for the admin to note the result of checking name and NIM against UPN data. Verification stays manual, as decided.
- MEM-3 (P0) Actions: **Approve** or **Reject with reason** (reason is required). Approve sets the member to Verified and unlocks member features in the web app.
- MEM-4 (P0) The member gets an email on approve and on reject (with the reason). A rejected member can correct their data and resubmit.
- MEM-5 (P0) Detect duplicates: warn when the NIM or email already belongs to another member before approving.
- MEM-6 (P1) Bulk approve (select several, confirm once), only from the queue and with a confirmation step.
- MEM-7 (P1) Queue notification to Membership Admins when the oldest pending request exceeds the SLA (suggested: reminder at 2 working days, decision within 3; the committee confirms).
- MEM-8 (P0) Student vs Alumni is derived from the study end date, as in the member PRD. Admin can correct it on the member detail page.

**2. Archive member**

- MEM-9 (P0) Archive a member with a required reason (for example: deceased, left the association, duplicate account, fraudulent). Archive is a soft state: no data is deleted.
- MEM-10 (P0) An archived member cannot log in, does not appear in the directory, the member-location map, the member count, or the scoreboard. Their published articles and comments stay visible on the user website (decided), with the author shown as Former member; only new activity is blocked.
- MEM-11 (P0) Restore an archived member to their previous state (Verified or Unverified). Every archive and restore is audited.
- MEM-12 (P1) Permanent deletion on request (UU PDP right to erasure): Super Admin only, with a two-step confirmation. It anonymises personal data and keeps non-personal records such as dues totals and event counts.
- MEM-13 (P0) Archive is blocked, with a clear message, for members currently holding an officer position in the leadership structure until an admin replaces them.

**3. Member detail**

- MEM-14 (P0) Member list with search (name, NIM, email), filters (status, member type, angkatan, city), sort and numbered pagination (25 per page); status badges: Unverified, Pending, Verified, Rejected, Archived.
- MEM-15 (P0) Detail page: profile data (name, angkatan, NIM, email, phone, home and office address, LinkedIn, photo, CV download), status and verification history (who, when, reason), consent record (what was accepted and when, as required by UU PDP), registration date and last login.
- MEM-16 (P1) Activity tabs: event history and points, dues status, job applications, submitted articles and businesses.
- MEM-17 (P0) Admins can edit data fields for corrections (for example a typo in NIM). Each edit is logged with old and new values.
- MEM-18 (P0) Personal data on this page is shown only to roles with the *View member detail* permission. Viewing a member's phone, email or CV is itself written to the audit log (privacy risk noted in the member PRD).
- MEM-19 (P1) Export of the member list as CSV, only for roles with the *Export members* permission, and logged.
- MEM-20 (P1) Import of legacy members from ikataupn.or.id (CSV upload with a preview and error report), to support the data migration decision.

**Acceptance criteria (B)**

- Given a pending member, when an admin approves, then the member sees the Verified badge on next page load and receives an email within 1 minute.
- Given an archived member, when anyone opens the public directory, then the member is not listed and the member count is reduced by one.
- Given an admin viewing a member's contact details, then an audit entry exists with admin, member, field group and time.

### 4.3 C. Manage News, Articles and Other User-Website Content

Every content type on the user website follows one common pattern so admins learn it once:

**List with filters → Detail/Edit → Status change (Approve / Publish / Unpublish / Remove) → Audit entry**

**Common content states**

| State | Meaning |
| --- | --- |
| Draft | Being written (author or admin) |
| Pending | Submitted by a member, waiting for admin approval |
| Published | Live on the user website according to its visibility |
| Rejected | Not approved, with reason, author notified |
| Unpublished | Taken offline, can be published again |
| Removed | Soft-deleted, hidden everywhere, restorable by Super Admin; no automatic purge until a retention period is decided |

**Common requirements (all content types)**

- CNT-1 (P0) List page with search, filter by status, author and date, sort by newest, numbered pagination.
- CNT-2 (P0) Visibility setting on every item: Public / Registered / Verified only, optionally restricted to Students or Alumni, matching the member PRD.
- CNT-3 (P0) Rich-text editor with image upload; cover image; autosave of drafts.
- CNT-4 (P0) Every status change and edit is audited (who, what, when, before and after for edits).
- CNT-5 (P0) Removing requires a confirmation dialog; for member-authored content the author gets a notification with the reason.
- CNT-6 (P1) Preview of how the item looks on the user website, per visibility (guest, unverified, verified).
- CNT-7 (P1) Scheduled publishing (publish at a chosen date and time).

**C1. News (Berita)**

- NWS-1 (P0) Create news: title, photos, body, optional source name and source URL, visibility, category. News is created only here (member PRD NEWS-2).
- NWS-2 (P0) Edit, publish, unpublish, remove.
- NWS-3 (P0) Feature flag "Top news" to control the lead item on the home page.
- NWS-4 (P1) Comment moderation queue: reported comments, hide / restore / delete, ban commenting for a member (links to MEM actions).

**C2. Articles (Artikel)**

- ART-1 (P0) **Approve article to be live:** a queue of Pending member articles. Admin opens the article, can read it with a preview, and chooses Approve (state becomes Published) or Reject with a reason.
- ART-2 (P0) **Edit article:** admins can edit title, body, cover, category (Scientific / Non-scientific) and visibility of any article. If the admin changes the body of a member article, the author must re-approve the change and the edit is marked "edited by admin" in the history; the author sees the diff and approves or rejects it; until then the live version stays unchanged, and after 7 days without an answer an admin decides to publish or discard the edit.
- ART-3 (P0) **Remove article:** soft-delete with a required reason. Removed articles disappear from the user website and from the author's public list, and the author sees the status and reason in their *My articles* page.
- ART-4 (P0) Admins can also write and publish their own articles directly (skip approval).
- ART-5 (P1) Request changes: send an article back to Draft with comments instead of a hard reject.
- ART-6 (P1) Version history with restore for edited articles.

**Acceptance criteria (C1, C2)**

- Given a Pending article, when a Content Admin approves it, then it appears in the correct list (Scientific or Non-scientific) on the home page within 1 minute, respecting its visibility.
- Given an article that has been removed, when a guest opens its old URL, then they see a not-found page and no content is returned by the API.
- Given an admin without the *Edit article* permission, then the Edit button is not shown and the API refuses edits.

**C3. Other user-website features (same pattern, phased)**

| Module | Admin actions needed | Priority |
| --- | --- | --- |
| Events | Create, edit, approve member-proposed events, guest form builder, remove | P1 |
| Event attendance and points | Set points per event, mark attendance, issue certificates | P1 |
| Jobs, final projects, scholarships | Create, approve member posts, "Apply in portal" on/off, view applications and CVs | P1 |
| Dues (Iuran) | Create yearly invoices, confirm or reject proof of payment | P1 |
| Leadership structure | Compose Dewan Pembina / Pengurus Pusat / Korwil hierarchy | P1 |
| Member businesses | Approve, edit, remove listings | P1 |
| Member card | Mark printed cards, check validity rules | P1 |
| Ad campaigns | Create campaigns (slot, image or text, link, dates, audience), see impressions and clicks | P2 |
| Library | Moderate uploads, handle copyright removal | P2 |
| Merchandise | Catalog (SKU, sizes) and order notifications | P2 |
| Self-assessment | Edit the question list and sections | P2 |
| Market price ticker | Choose source, override values | P2 |
| About and home hero | Edit vision, mission, welcome, hero pictures | P1 |

## 5. Permission Matrix (v0.2)

Permissions are the unit the Super Admin assigns to roles. Names are action-based so new modules add new permissions without changing the model.

| Area | Permissions |
| --- | --- |
| Admins and roles | Manage admins, Manage roles (Super Admin only) |
| Members | View members, View member detail (personal data), Verify member, Archive / restore member, Edit member data, Export members, Delete member permanently (Super Admin only) |
| News | View news, Create / edit news, Publish / unpublish news, Remove news |
| Articles | View articles, Approve / reject article, Edit article, Remove article, Create article |
| Comments | Moderate comments |
| Audit | View audit log |
| (later modules) | Manage events, Manage merchandise, Manage jobs, Manage final projects, Manage scholarships, Manage businesses, Manage leadership structure, Moderate library, Manage ad campaigns, Confirm dues (one permission per module in the prototype; each can later be split into view, create/edit, approve, remove) |

Rules: deny by default; permissions are checked on the server for every request; an admin with no permission in an area does not see its menu.

## 6. Non-Functional Requirements

- **Security:** hashed passwords (argon2 or bcrypt), HTTPS only, secure and HttpOnly cookies, CSRF protection, rate limits on login and reset, file-type and size validation on uploads, HTML sanitisation of rich text (XSS) on save and on render.
- **Privacy and compliance (UU PDP):** least-privilege access to personal data, audit of every view of contact details and CVs, retention rules, ability to erase on request, consent records stored per member.
- **Auditability:** immutable audit log (who, role, action, target, before/after, IP, time). Viewable and filterable by the Super Admin; no one can edit or delete entries.
- **Performance:** list pages respond in under 2 seconds with 10,000 members and 5,000 content items; server-side pagination only.
- **Reliability:** daily database backup; restore tested before launch.
- **Usability:** responsive from desktop down to phone width (the sidebar collapses to a scrollable top bar), bilingual UI (Bahasa Indonesia and English), keyboard friendly, clear empty and error states. Dialogs trap focus, close on Escape and return focus to the trigger; status and error messages are announced to assistive technology.
- **Notifications:** transactional emails for admin invitation, password reset, member approved or rejected, article approved, rejected, removed, or edited and awaiting author re-approval.

## 7. Integration with the Member Web App

The dashboard and the member web app share one API and database, so the contract must be defined early (listed as a dependency in the member PRD).

| Event in dashboard | Effect in member web app |
| --- | --- |
| Approve member | Member becomes Verified; badge, directory, map and member features unlock |
| Reject member | Member sees the rejection reason and can resubmit |
| Archive member | Member cannot log in; removed from directory, map, counts, scoreboard |
| Publish / unpublish news or article | Item appears or disappears on home and list pages, per visibility |
| Edit article | Author is asked to re-approve; updated content is shown only after approval |
| Remove article | Hidden everywhere; author sees status and reason |

Shared rules: one source of truth for member status, visibility and content state; caches must be invalidated or kept under 1 minute so changes show up quickly.

## 8. Suggested Data Model (high level)

- **AdminUser** (id, name, email, password hash, status, 2FA secret, last login)
- **Role** (id, name) and **Permission** (key) with **RolePermission**; **AdminRole** (admin, role)
- **Invitation** (admin, token hash, expires, used)
- **Member** (existing; adds status, archived_at, archived_reason, verified_by, verified_at, rejection_reason)
- **MemberStatusHistory** (member, from, to, by admin, reason, time)
- **Content** per type (news, article) with status, visibility, author type (member / admin), author id, removed_at, removed_reason
- **ContentRevision** (content, editor, diff or snapshot, time)
- **AuditLog** (admin, action, target type and id, before, after, ip, time)

## 9. Success Metrics

- Median time from member signup to verification (target agreed with the committee, suggested under 3 working days).
- Share of pending members cleared within SLA.
- Median time from article submission to decision.
- Number of admin actions per month, and share of actions done by roles other than Super Admin (shows delegation works).
- Zero unauthorised access incidents; 100% of sensitive actions present in the audit log.

## 10. Release Phasing

**Phase 1 (MVP):** Seed Super Admin, login / logout / reset, two-factor for all admins, create admins and roles, permission checks, audit log; member verification queue, archive and restore, member list and detail; news CRUD and publish; article approval, edit and remove.

**Phase 2:** Bulk actions, comment moderation, events and attendance, careers and applications, dues confirmation, leadership structure, business and member-card admin, legacy member import, article version history, scheduled publishing.

**Phase 3:** Ad campaigns, library moderation, merchandise, self-assessment editor, market price source, reports and analytics, CSV exports.

## 11. Risks

- **Privacy exposure** through admin access to personal data; mitigated by least-privilege roles and audit of every view.
- **Single point of failure** if only one Super Admin exists; mitigated by ADM-A3 and ADM-A4.
- **Verification bottleneck** if admins are slow; mitigated by queue, SLA alert and bulk approve.
- **Admin editing member content** can cause disputes; mitigated by notification, history and clear "edited by admin" marking.
- **Scope** of covering all user-website modules; mitigated by one shared content pattern and the phasing above.
- **Volunteer turnover:** admins change often; mitigated by simple roles, disable instead of delete, and handover through the audit log.

## 12. Decisions and Open Questions

**Decisions confirmed on 2026-11-17**

| Topic | Decision |
| --- | --- |
| Initial Super Admin | A dummy Super Admin is seeded for the prototype and development; the real owner and a backup are named before production |
| Two-factor | Required for every admin, not only the Super Admin |
| Verification SLA | Confirmed: decision within 3 working days, reminder to Membership Admins at 2 working days, median under 1 working day |
| Edited member articles | The author must re-approve an admin's edit; the live version stays unchanged until then, and after 7 days without an answer an admin decides to publish or discard it |
| Archived members' content | Published articles and comments stay visible, with the author shown as Former member |
| Korwil scoping | No region scoping; the Super Admin assigns each Korwil role's permissions |
| Retention | No retention period for now; the Super Admin decides later, and nothing is purged automatically |
| Tech stack | NestJS backend with a React and Mantine front end, in the same TypeScript family as the member app (section 13) |

**Still open**

Nothing blocks the first build. Before production, name the real Super Admin and a backup.

## 13. Proposed Tech Stack

TypeScript end to end: a NestJS API and a React front end with Mantine, matching the member portal's UI library. The dashboard and the member app share one API and one database.

| Layer | Choice | Why |
| --- | --- | --- |
| Dashboard front end | React (TypeScript, Vite) with Mantine | Same component library as the member portal; no server rendering needed behind a login |
| Backend API | NestJS (TypeScript), shared with the member app | One source of truth for member status and content state; one language across both products |
| Database | PostgreSQL with Prisma (or TypeORM) migrations | Relational data: members, roles, permissions, audit log |
| Authentication | Passport with server-side sessions in HttpOnly cookies, argon2 password hashing, TOTP (otplib) | Covers AUTH-1 to AUTH-6 and session rules |
| Authorization | NestJS guards with a permission decorator on every endpoint, deny by default | Matches the permission matrix in section 5 |
| Validation | class-validator DTOs on every request | File type, size and input checks (security requirement) |
| Rich text | TipTap editor with server-side HTML sanitising | Mantine has a TipTap integration; prevents XSS |
| Files | S3-compatible object storage | CVs, covers, flyers, proof of payment |
| Email | Resend or SMTP | Invitations, approvals, re-approval requests |
| Audit log | Append-only PostgreSQL table; the app database user has no update or delete rights | Entries cannot be edited or removed |
| Delivery | Docker, GitHub Actions CI/CD | Repeatable deploys and a tested restore of backups |

## 14. Prototype Scope and Updates (v0.4)

The clickable admin prototype now covers every module below, so Phase 2 and Phase 3 items in section 10 (events, careers, dues, businesses, library, merchandise, ads) are shown in it as working screens on dummy data. All of them follow the common list, edit, approve or remove, audit pattern from section 4.3.

| Sidebar item | What admins do | Permission |
| --- | --- | --- |
| Overview | Read-only dashboard: key totals and waiting queues, member growth by month, member status and city mix, approval queue, news topics and most-read story, article category interest, top job applicants, event registration vs attendance, dues collection, merchandise demand | Everyone, each card filtered by permission |
| Members | Verify, reject, archive, restore, view detail | members.view, members.detail, members.verify, members.archive |
| News | Create, edit, publish, unpublish, remove | news.manage |
| Articles | Approve, reject, edit (author re-approves), remove | articles.approve, articles.edit, articles.remove |
| Events | Create, approve member proposals, edit, set points, mark attendance, remove | events.manage |
| Merchandise | Catalog with SKU and sizes; order notifications marked handled | merch.manage |
| Leadership | Compose Dewan Pembina, Pengurus Pusat and Pengurus Korwil from chair down; only verified members can be officers; link a Korwil officer to a role that sets what the region can do | lead.manage |
| Jobs | Approve member posts, apply-in-portal on or off, view applications with CVs | jobs.manage |
| Final projects | Same pattern as jobs, no apply button | finals.manage |
| Scholarships | Same pattern as jobs, no apply button | schol.manage |
| Businesses | Approve, edit, remove alumni business listings | biz.manage |
| Library | Moderate member uploads | lib.manage |
| Ad campaigns | Slot (big, medium, small), audience, dates | ads.manage |
| Dues | Confirm or reject proof of payment | dues.manage |
| Admins and roles | Invite admins, custom roles, assign roles per person | admins.manage (Super Admin only) |
| Audit log | Read-only history of admin actions | audit.view |

**Navigation rules**

- Every module is one item in a left sidebar, identified by its label and icon; opening it shows its screen in the main area. Navigation is never done through cards on the overview.
- The sidebar can be collapsed to an icon rail with tooltips (desktop) or hidden behind the header toggle (phone). The chosen state is remembered between visits.
- An item is hidden when the signed-in admin has none of its permissions. Admins and roles is visible only to the Super Admin (ADM-7).
- Overview is visible to every signed-in admin, but each statistic and chart is shown only when the admin can open the module it belongs to.
- Overview contains read-only statistics and charts only; it has no edit or approval controls.

**Custom roles**

- Role names and their permissions are fully custom: the Super Admin creates, renames, edits and deletes roles, and picks any mix of permissions.
- Each admin can hold any combination of roles, so the Super Admin can grant every person different access.
- A role that is still assigned cannot be deleted; renaming a role keeps its assignments; the Super Admin role is fixed and cannot be edited or removed.
- Manage admins is reserved for the Super Admin and is not offered when composing custom roles. The Super Admin cannot change their own roles (ADM-8).
- Permission changes apply on the admin's next action.

**Prototype behaviour notes (v0.4)**

- Any admin who can open Articles can read an article read-only, so an approver without Edit article can read before deciding. Admin-authored drafts can be published from the list.
- Archived members restore to the status they held before archiving (Verified or Pending), matching MEM-11.
- Dues invoices move Awaiting payment → Proof uploaded → Confirmed or Rejected; the prototype simulates the member uploading proof.
- Removed news, articles, events, community listings and merchandise stay in their list behind a status filter and can be restored by the Super Admin.
- Members, news and articles have search and status filters; reason dialogs reject empty input; duplicate checks cover both NIM and email.
- The sidebar shows an icon for every module and can be collapsed to a 64 px rail or hidden on phone. Icon-only items keep accessible names and tooltips, and the collapsed state is remembered.
- Overview charts are computed from the demo records when the page renders: registrations by month, status and city; approval queues; news views by topic and most-read story; article reads by category; applications per job applicant; event registrations vs attendance; 2026 dues by status; and ordered merchandise units.
- News and article views/likes, job applications, historical event attendance, dues invoices and merchandise orders are simulated demo data. Production would source them from site analytics and the application database.
- Every chart has a text alternative: visible labels and values (the member-growth chart labels each monthly point), an accessible summary, and legends that state counts.

**Not yet in the prototype:** member card print marking, self-assessment question editor, market price ticker source, comment moderation queue, About and home editor, updating a member's score from event attendance, numbered pagination, the rich-text editor with image upload, scheduled publishing, admin list search/status filters, the admin profile page (ADM-8), and analytics date-range filters or chart export.

## 15. Prototype Link and Change Log

**Clickable prototype (dummy data, saved in the browser):** open `ikata-admin-prototype.html` from this repository. Use **Reset demo** in the header to restore the seeded data.

Demo accounts: superadmin@ikata.example / Admin123!, content@ikata.example / Content123!, membership@ikata.example / Member123!. Two-factor demo code: 123456. Sign in as each account to see how the sidebar changes with permissions.

| Version | Changes |
| --- | --- |
| v0.1 | First draft: authentication and admin management (A), member management (B), news and article management (C) |
| v0.1, decisions | Dummy Super Admin; two-factor for all admins; SLA of 3 working days with a reminder at 2; author re-approves admin edits (7-day timeout); archived members' content stays visible as Former member; no Korwil region scoping; no retention period yet; NestJS backend with React and Mantine |
| v0.2 | Sidebar navigation for every module; Overview shows stats only; fully custom roles and permissions assigned per person; added modules to the prototype: events with attendance, merchandise, jobs with applications, final projects, scholarships, businesses, library, ad campaigns, dues, leadership structure |
| v0.3 | Prototype hardening: restore-to-previous-state, NIM and email duplicate warnings, read-only article view for approvers, admin article drafts, Super-Admin-only admin and role actions, news and merchandise removal/restore, dues invoice lifecycle, search and status filters for members, news and articles, accessible dialogs (focus trap, Escape, backdrop close, focus return), mobile navigation, phone-width layout, status colours, empty states, stricter reason validation; sidebar icons and a collapsible/hideable sidebar with remembered state; PRD usability and prototype notes updated |
| v0.4 | Overview rebuilt as a read-only analytics dashboard: eight permission-aware KPIs and ten charts (member growth, status, cities, approval queue, news topics and most-read story, article category interest, top job applicants, event registered vs attended, 2026 dues collection, merchandise demand); demo data expanded to 20 members, more news/articles/jobs/events/orders/dues, and simulated views/likes; uniform equal-height card grid with labelled values; inline favicon; PRD version, overview rules and prototype notes updated |

**Still to add in the prototype:** member card print marking, self-assessment question editor, market price ticker source, comment moderation queue, About and home editor, event scoring that updates member scores, numbered pagination, the rich-text editor with image upload, scheduled publishing, admin list search/status filters, the admin profile page, and analytics date-range filters or chart export.
