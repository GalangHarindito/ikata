# IKATA 2.0 – Product Requirements Document (v0.2.1 Draft)

**Project:** Pengembangan Sistem Informasi IKATA UPN Yogyakarta v2.0.0 (revamp of ikataupn.or.id)
**Author:** Galang Harindito · **Status:** Updated draft for review (prototype v2 built 2026-10-29; update log 2026-11-01) · **Source:** Notion page "IKATA 2.0"

## 1. Overview

IKATA 2.0 is a member portal for the alumni association of Mining Engineering, UPN Veteran Yogyakarta. It replaces the existing public website with a modern, role-aware web app where alumni and students stay connected to the organization and to each other: reading mining news and articles, joining events, finding jobs and scholarships, sharing a library of books and journals, promoting member businesses, and managing membership dues.

Content is created either by members (with admin approval) or by admins through a **separate admin dashboard**, which is a sibling product to this web app.

## 2. Goals and Non-Goals

**Goals**

- Give members a reason to log in regularly (news, events, jobs, directory).
- Build a trusted, verified member base with a searchable directory and a world map of where members work.
- Reduce admin effort: online event registration, job applications with CV collection, dues tracking with payment proof.
- Deliver a clean, professional, modern UI built on Mantine.

**Non-Goals (v2.0)**

- Online payment gateway (dues use manual proof-of-payment upload).
- Merchandise checkout (orders are a notification to admin only).
- Native mobile apps (responsive web only).
- Building the admin dashboard itself (specified separately; this PRD lists only what the web app needs from it).

## 3. Users and Roles

| Role | Definition | Access |
| --- | --- | --- |
| Guest (umum) | Not registered, non-member | Public pages only: home, About, public news/events/jobs |
| Registered – Unverified | Signed up, awaiting admin verification | Profile editing, public content, banner prompting verification |
| Verified Member | Verified by admin | Full member features, role-gated content |
| Admin | Operates via the admin dashboard; admins are created and permissioned by a Super Admin | Verification, content publishing, moderation, dues, reports |

Member type (a profile attribute, separate from role): **Alumni** (study end date filled) or **Student** (study end date empty).

Every piece of content (news, article, event, job, final-project listing, scholarship) carries a **visibility setting**: Public / Registered / Verified only, optionally restricted further by member type (student / alumni).

## 4. Functional Requirements

Priority: **P0** = MVP, **P1** = v2.0 release, **P2** = later.

### 4.1 Authentication

- AUTH-1 (P0) Register with name, class year (angkatan), NIM, email, password + confirmation. Account starts as Unverified. Registration includes a consent checkbox explaining what other members will see.
- AUTH-2 (P0) Login. *Decided: log in with email and password.*
- AUTH-3 (P0) Forgot password: email a reset link; user sets a new password and returns to login.
- AUTH-4 (P0) Email verification before the account can be submitted for admin review.
- AUTH-5 (P0) Admin verification queue in the admin dashboard (approve / reject with reason; user is notified by email). Verification is manual: the admin checks name and NIM against UPN data.

### 4.2 News (Berita)

- NEWS-1 (P0) List and detail pages with photos, description, source name and URL (optional).
- NEWS-2 (P0) Published only via the admin dashboard.
- NEWS-3 (P0) Role-based visibility.
- NEWS-4 (P1) Comments and replies (one level of threading), with report/hide moderation.

### 4.3 Articles (Artikel)

- ART-1 (P1) Members and admins can submit articles (scientific or non-scientific) with a rich-text editor and cover image.
- ART-2 (P1) Member-submitted articles go through admin approval (Draft → Pending → Published / Rejected).
- ART-3 (P1) Role-based visibility; comments between members. Home shows scientific and non-scientific articles as two separate lists.

### 4.4 Events

- EVT-1 (P0) Events are created by admins in the admin dashboard, or by verified members through a four-step form (details, audience, guest form builder, review); member events stay Pending until an admin approves them.
- EVT-2 (P0) Audience setting: students only / alumni only / general; plus role visibility.
- EVT-3 (P0) Registered members register with one click ("Daftar").
- EVT-4 (P1) Non-members see a popup "Are you an IKATA member?"; if not, they fill an event-specific form configured in the admin dashboard.
- EVT-5 (P1) Member's event history (My events): the member's attended and registered events grouped into Past, Current and Upcoming tabs, opening on Current, with status, certificates and event-based score. Admins assign points per event; registering and attending adds to the member's total, and a scoreboard visible to all members ranks them (gamification). Members can always see their own score. Admins mark attendance; attendance adds points and unlocks a printable certificate.

### 4.5 Careers (Lowongan, Tugas Akhir, Beasiswa)

- JOB-1 (P0) Job listing with content as text or an uploaded flyer; role-based visibility.
- JOB-2 (P0) Per-listing setting: "Apply in portal" on/off. If off, no Apply button.
- JOB-3 (P1) Apply in portal sends the member's CV to the admin dashboard automatically; if no CV is uploaded, prompt the user to upload one first.
- JOB-4 (P1) Listings can be posted by members or admins; member posts need admin verification.
- JOB-5 (P1) Final-project (Tugas Akhir) listings: same as jobs, restricted to student members.
- JOB-6 (P1) Scholarship listings: same as jobs, never with an Apply button.
- JOB-7 (P1) Member can see their application history.
- JOB-8 (P1) Each kind has its own page (Jobs, Final projects, Scholarships), following ikataupn.or.id/lowongan. A tab bar under the page title switches between the three kinds in one click, showing the visible listing count per tab and marking the active tab; it works on mobile and desktop, localised to the current language (Jobs / Final projects / Scholarships or Pekerjaan / Tugas akhir / Beasiswa). Layout, modeled on LinkedIn Jobs: a search bar (keyword and location) and filter chips (All / Easy apply / External / Organization; the apply chips are hidden on Scholarships, which never apply in the portal). On desktop (1000 px and up) the list of listings sits on the left and the description of the selected listing on the right, opening on the first result and with the selected row highlighted. On mobile the listings are shown as stacked cards, and tapping a card opens the description in a modal. With no data the page says "Belum ada data ditampilkan"; when filters return nothing it explains the empty state and offers to clear the filters.

### 4.6 Library (Perpustakaan)

- LIB-1 (P2) Members upload books or journals; the public view shows a summary only (no in-browser reading).
- LIB-2 (P2) Download is allowed by role; otherwise by request to the uploader, who approves or declines.
- LIB-3 (P1) Library items are shown as cards with a cover picture; clicking a card opens a short summary with the download or request action.

### 4.7 Merchandise

- MER-1 (P2) Catalog managed in the admin dashboard (description, SKU, sizes).
- MER-2 (P2) "Order" sends a notification to the admin; no payment in the app.

### 4.8 Leadership Structure (Susunan Pengurus)

- ORG-1 (P1) Admin composes the structure: Dewan Pembina, Pengurus Pusat, Pengurus Korwil; chair down to members.
- ORG-2 (P1) Only verified members can be selected as officers. Korwil (regional) membership affects permissions, not only display; the Super Admin assigns which permissions each Korwil role gets. Hierarchical display.

### 4.9 Member Businesses

- BIZ-1 (P1) Verified members create and manage business listings (fields: business name, category, description, logo and photos, owner, city, phone or email, website or Instagram).
- BIZ-2 (P1) Public/members browse the business directory.

### 4.10 About (Tentang)

- ABT-1 (P0) What IKATA is, vision and mission, chairman's welcome.
- ABT-2 (P1) Interactive member distribution map (zoom and pan, default Indonesia, worldwide), plus total member count. Based on work address, shown as city-level counts rather than exact addresses. The same map and city-count panel appear on the member directory, filtered to the current search.

### 4.11 Member Dashboard

- DASH-1 (P0) After login, the header shows the verified / unverified badge, a score pill with the member's points and leaderboard rank, and the member's avatar at the top right. The member's name is not shown in the header; it appears in the account menu. The menu stays hidden until the member clicks it and lists Profile, Create, Member data, My events, Articles, Dues, Apply job history, Self-assessment, Scoreboard, Member card (verified alumni only) and Sign out.
- DASH-2 (P0) Profile: name, angkatan, phone (optional), email, home address, office address, photo, CV upload, study end date, LinkedIn URL.
- DASH-3 (P0) Member directory: card grid (photo, name, angkatan) with search/filter and numbered pagination (12 cards per page), plus the interactive member-location map and city-count panel described in ABT-2, filtered to the current search. Detail popup shows name, NIM, angkatan, LinkedIn. Every verified member is listed; there is no opt-out. Members can see how many alumni work in each location, based on work address.
- DASH-4 (P1) **Contact request:** a member requests another's phone/email; the system emails the target; if the target clicks "Bagikan", the system emails the requester the contact details. Declining or ignoring shares nothing.
- DASH-5 (P1) Create: event proposal, business listing.
- DASH-6 (P1) My events, my articles, my applications (see above).
- DASH-7 (P1) Dues (Iuran): yearly dues (students are exempt): payment history, outstanding invoices, upload proof of payment, view proof; admin confirms in the dashboard.
- DASH-8 (P2) Self-assessment: a short questionnaire on skills and motivation, written by admins, displayed as a capability radar (spider) chart; each member sees only their own result.
- DASH-9 (P1) Member card, for verified alumni only (students cannot use it): a digital card with name, class year, NIM, member ID and validity that can be downloaded. Alumni can request a printed card, to be picked up at the IKATA office or sent to the home address; an admin marks it printed.
- DASH-10 (P1) Scoreboard page, visible to all members, in two tabs. **My score:** total points, leaderboard position, attended-event history with points and certificates, next registered event with its potential points, and the member's submitted articles. **Leaderboard:** top-three podium and the full ranked list, with the member's own row highlighted and their position shown where they actually rank (not pinned to the top).

### 4.12 Home Page and UI

- UI-1 (P0) Mantine component library; clean, professional theme; responsive.
- UI-2 (P0) Home order: hero with pictures, market price ticker, news, upcoming events, articles (scientific and non-scientific in two lists), latest careers. The scoreboard is not shown on home.
- UI-3 (P1) Ad spots in three sizes: big (wide banner), medium (tile) and small (strip), placed on home, news, events, articles and the career pages. A spot shows only when an active campaign matches the date and audience; otherwise it is hidden and the layout closes up.
- UI-4 (P1) Home shows the market prices as a single-line ticker that moves automatically and pauses when the cursor is over it (also with a Pause button): coal (Newcastle 6000 kcal, Indonesian HBA reference) and minerals (nickel, copper, gold, tin), each with unit and daily change. The price source or feed is still to be chosen. The prototype shows sample values.
- UI-5 (P0) Navigation is a top bar with all links visible from 1100 px up; below that (phones, tablets and narrow windows) the links collapse into a hamburger menu. The design is mobile-first and responsive, with a fluid type scale from 320 to 1440 px and a content width of up to 1280 px. The header compacts (tighter spacing, icon-only search below 1190 px) so every menu item stays visible without clipping. Login, Register, the verified badge, the score/rank pill and the user avatar sit at the right of the header; the member name is not shown there.
- UI-6 (P0) The Bahasa Indonesia / English switch is a website feature in the header.
- UI-7 (P0) The footer lists all menu links and stays at the bottom of the screen.

## 5. Permissions Summary

| Capability | Guest | Unverified | Verified |
| --- | --- | --- | --- |
| Read public content | ✔ | ✔ | ✔ |
| Read role-gated content | ✖ | per setting | ✔ |
| Comment | ✖ | ✖ | ✔ |
| Register for events | via form | via form | one click |
| Apply to jobs | ✖ | ✖ | ✔ |
| Submit article / job / business | ✖ | ✖ | ✔ (approval where noted) |
| Member directory and contact request | ✖ | ✖ | ✔ |
| Dues | ✖ | ✖ | ✔ |

## 6. Non-Functional Requirements

- **Privacy and compliance:** personal data (phone, email, addresses, CV) is governed by Indonesia's Personal Data Protection Law (UU PDP). Collect explicit consent at registration; contact details are shared only through the contact-request flow; all verified members appear in the directory and map (no opt-out, per the committee's decision), and contact details are shown only through the contact-request flow.
- **Security:** hashed passwords, rate-limited login and reset, email-verified accounts, file-type and size validation on uploads (CV, flyers, proof of payment, library files).
- **Performance:** pages load in under 3 seconds on a typical mobile connection in Indonesia; images optimized.
- **Accessibility and language:** bilingual UI (Bahasa Indonesia and English) with a language switcher; WCAG AA contrast.
- **Notifications:** transactional email for verification, password reset, contact request, event registration, application, dues confirmation.
- **Auditability:** admin actions (verify, approve, reject, publish) are logged.

## 7. Success Metrics

- Registered members and verified-member rate (target to be set with the committee).
- Monthly active members; share of verified members who log in at least once a month.
- Event registrations made through the portal vs. manual.
- Time from signup to verification (admin SLA).
- Number of job posts, applications and member-submitted articles per month.
- Dues collected with proof uploaded through the portal.

## 8. Dependencies and Assumptions

- A separate admin dashboard exists or is built in parallel, with a Super Admin who creates admins and controls their permissions; the API contract between the two must be defined early.
- Existing member data from ikataupn.or.id will be migrated for production; the demo prototype uses dummy data only.
- Transactional email provider (e.g., SMTP or Resend) and object storage for uploads.
- A geocoding service to convert work addresses into map coordinates.

## 9. Risks

- **Scope:** 12 modules plus an admin dashboard is large for a first release; mitigated by the phasing in section 10.
- **Verification bottleneck:** if admins are slow, new members churn; needs an SLA and queue notifications.
- **Privacy complaints** from directory/map exposure; mitigated by explicit consent at registration and by sharing contact details only through the contact-request flow.
- **Moderation load** from comments, member-posted content and library uploads.
- **Copyright** risk in the library and in news that is sourced from third parties.

## 10. Release Phasing

**Phase 1 (MVP):** Auth and verification, roles and visibility, home, news, events, jobs (read plus basic apply), profile, member directory, About with static content.

**Phase 2:** Comments, articles with approval, event forms for non-members, contact-request flow, member map, leadership structure, business directory, dues, final-project and scholarship listings, job application history.

**Phase 3:** Library, merchandise ordering, self-assessment radar, ad spots, event scoring and certificates.

## 11. Demo Prototype Scope

A clickable front-end prototype (vanilla JavaScript, dummy data, no real backend) to validate the experience with the committee:

1. Home page with carousel, top news, events.
2. Register, then "pending verification" state; a toggle to simulate admin approval.
3. News list and detail with role-gated items (locked state for guests).
4. Event detail with "Daftar" and the non-member popup.
5. Jobs list with and without the Apply button.
6. Member dashboard: avatar menu with verified badge, profile edit, scoreboard, self-assessment radar chart, event history with certificates, member card, member directory cards, contact request flow, dues screen.
7. About page with a member map (sample points, city-level counts, with zoom and pan).

## 12. Decisions and Open Questions

**Decisions confirmed on 2026-10-29**

| Topic | Decision |
| --- | --- |
| Login | Email and password |
| Verification | Manual: admin checks name and NIM against UPN data |
| Dues (Iuran) | Yearly membership fee; students are exempt, alumni pay; the web app shows invoices and takes proof of payment, the accounting department confirms |
| Event score | Gamification: admin sets points per event, attendance adds to the total |
| Scoreboard | Visible to all members; each member also sees their own score |
| Self-assessment | Skills and motivation questions written by admins, shown as a radar chart; result visible to the member only |
| Directory and map | No opt-out; every verified member appears; the map shows city-level counts |
| Personal data consent | Consent checkbox at registration explaining what other members will see |
| Member business listing | Name, category, description, logo and photos, owner, city, phone or email, website or Instagram |
| Korwil structure | Affects permissions; the Super Admin assigns what each Korwil role can do |
| Admin ownership | Super Admin creates admins and controls their permissions |
| Admin dashboard | Built separately, later; this PRD and the prototype cover the member web app only |
| Language | Bilingual: Bahasa Indonesia and English |
| Data migration | Yes for production; the prototype uses dummy data |

**Further decisions from the prototype review (2026-10-29)**

- Navigation: top bar on all screens; login, register, verified badge and user at the right.
- Language switch is part of the website header, not a demo control.
- Home order: hero, price ticker, news, events, articles (scientific and non-scientific), careers. No scoreboard on home.
- Market prices: one-line ticker that moves automatically and pauses on hover.
- Ads: big, medium and small spots; hidden when no active ad.
- Careers: three pages, list on the left and description on the right.
- Library: card grid with cover pictures; a click shows a short summary.
- Member card: verified alumni only; download or request a printed card; students cannot use it.
- Footer: all menu links, always at the bottom.

**Still open**

Nothing blocks the prototype. The yearly dues amount for alumni will be set by the committee later; the prototype uses a dummy amount. For the committee: the current site has five leadership groups (Dewan Pengawas, Pengurus Pusat, Pengurus Bidang, Koordinator Wilayah, Koordinator Angkatan) and a Koperasi IKATA menu; decide whether v2 keeps them. Also confirm whether the member card should be valid only when yearly dues are confirmed.

## 13. Prototype v2 Plan

Prototype v2 replaces the v0.1 demo with a full-function, single-file vanilla JS app: every P0 and P1 feature in this PRD works end to end on dummy data, and the look is rebuilt from scratch. The detailed build plan is a separate document. Status: phases 1 to 6 are built and published; phase 7 (polish) is in progress.

### 13.1 What changes from v0.1

| Area | v0.1 | v2 |
| --- | --- | --- |
| Layout | Top bar, one card grid | Top navigation bar (hamburger menu on phones), bento home, notification bell, footer with all menu links; Ctrl+K search planned |
| Visual identity | Navy and amber, identical cards | Mineral-lab look: ink, malachite green, sulphur yellow, a strata-stripe motif, contour-line backgrounds |
| Cards | One card type | Six types: feature, compact row, stat, ticket, ranked, profile flip |
| Forms | Register and login only | Create event (4 steps), self-assessment (guided), article submit, business, profile edit, guest event form |
| Ads | None | Three sizes (big, medium, small) in several places, driven by data; a spot with no active ad is removed from the layout |
| Features | About half | All P0 and P1, plus library and merchandise |
| State | Resets on reload | Saved in the browser, with a Reset demo button |

### 13.2 Card system

- **Feature card:** large image area, tag, title, role-lock state. Used for the lead news and the next event.
- **Compact row:** one line per item, for news lists, jobs and applications.
- **Stat card:** value, unit, daily change. Used for market prices, member count, score.
- **Ticket card:** date stub on the left, details on the right, register button. Used for events.
- **Ranked (ordered) card:** numbered, strictly ordered cards. Podium for the top three on the scoreboard, then a ranked list. The same pattern gives the numbered verification tracker (Registered, Email verified, Admin review, Verified) and the leadership hierarchy from chair to members.
- **Profile flip card:** front shows photo, name and class year; back shows NIM, LinkedIn and the contact-request button.

### 13.3 Ads placement

Ads are data, not markup: a list of campaigns, each with a slot, image or text, link, start and end date and audience (all, alumni, students).

| Slot | Position | Behaviour |
| --- | --- | --- |
| Big | Home, below the market price ticker | Wide banner, one campaign at a time |
| Medium | Home beside the careers list; side column on News | Rectangle tile |
| Small | Home, News, Events, Articles and the career pages | Single-line strip labelled "Sponsored" |

Rules: a slot renders only when an active campaign matches the viewer; otherwise it is removed and the layout closes up. A demo switch turns ads on and off to show this. Impressions and clicks are counted in the browser to show what an advertiser would see.

### 13.4 Forms

**Create event (4 steps):**

1. Details: title, description, date and time, place or online link, cover image.
2. Audience: students, alumni or general; role visibility; capacity; registration on or off.
3. Registration form builder for non-members: add, reorder and remove fields (text, choice, file).
4. Preview and submit. The event enters "Pending approval"; a demo admin panel approves it, and it then appears in Events.

Validation per step, draft kept if the member leaves, and an edit-before-submit review.

**Self-assessment:** one question per screen, five-point scale, with a progress bar. Sections: technical skills, leadership, communication, networking, motivation. Questions come from an admin-editable list. The result is a radar chart with a comparison to the previous attempt and a short written summary. Only the member sees it.

### 13.5 Feature scope (all working)

| Group | Working functions |
| --- | --- |
| Identity | Register with consent, email verification step, login, forgot password, manual verification tracker, role switcher |
| Content | News with role lock, source and comments with replies; articles with submit and approval; locked-content states |
| Events | Ticket cards, one-click register, non-member popup and form, create event, My events with Past / Current / Upcoming tabs, certificate (printable), points |
| Careers | Jobs, final projects, scholarships; apply or no-apply per listing; CV prompt; application history |
| Members and leadership | Member directory with search, filters, numbered pagination and the member-location map, contact request and "Bagikan", leadership hierarchy, member businesses |
| Library and merch | Upload with summary view, download by role or by uploader approval; merchandise with sizes and an order notification |
| Member area | Avatar menu with header score/rank pill, profile edit with CV upload, scoreboard in My score and Leaderboard tabs, self-assessment, yearly dues with proof upload (alumni only) |
| Platform | Bilingual UI (Bahasa Indonesia and English), market price panel, command palette, notifications, demo admin panel, Reset demo |

### 13.6 Build phases

1. **Foundation:** design tokens, app shell, router, store with saved state, i18n, seed data.
2. **Identity:** register wizard, verification tracker, roles, notifications.
3. **Content and events:** news, articles, comments, event tickets, create-event form, careers.
4. **Members and library:** directory with flip cards, contact request, zoomable map, hierarchy, businesses, library, merchandise.
5. **Member area:** profile, history and certificates, scoreboard podium, dues, self-assessment.
6. **Home and ads:** bento home, market prices, ad slots with the on/off switch.
7. **Polish:** command palette, responsive layout, keyboard focus, reduced motion, demo script.

Each phase ends with a published, clickable version so you can review it before the next one starts.

### 13.7 Demo script (about 8 minutes)

Guest views home and locked news, then registers with consent. The verification tracker shows "Admin review"; the demo admin approves. The member registers for an event and earns points, creates an event through the four-step form, and completes the self-assessment. The member requests a contact, sees the map, and uploads dues proof. Finally, ads are switched off to show the slots disappear.

### 13.8 Constraints and risks

- One HTML file will grow to roughly 80 to 120 KB; phases keep it reviewable.
- No backend: all data is dummy and saved in the browser only.
- Mantine is not used; the look follows a small token set defined in phase 1.
- Market prices stay sample values until a price feed is chosen.

### 13.9 Update log

**2026-11-01**

- Scoreboard split into two tabs: My score (own points, position, attended events with points and certificates, next registered event with potential points, submitted articles) and Leaderboard (podium plus full ranked list, with the member's own row highlighted at their real position, not pinned to #1).
- My events grouped into Past, Current and Upcoming tabs, opening on Current.
- Header shows the score and leaderboard rank in a pill after the verified badge; the member name is removed from the header.
- Member data page gained the interactive member-location map with city-level counts (following the active search and filters) and numbered pagination, 12 cards per page.
- Responsive pass: fluid type scale and every route verified from 320 to 1440 px with no horizontal overflow.
