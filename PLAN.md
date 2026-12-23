# PLAN.md — Résidence d'Alger Implementation Roadmap

> **Current focus — Phase 1, task 1.1.** Confirm the project root and tooling before scaffolding. All implementation and verification checkboxes start open.

## Current execution state

| Field | Current value |
| --- | --- |
| Project status | Planning complete for the first task. Application development has not started. |
| Current phase | 1 — Foundation and project scaffold |
| Current task | 1.1 — Inspect the workspace and establish the development baseline |
| Last completed task | None |
| Last verified milestone | None |
| Blockers for the current task | None identified |
| Pending decisions | See D01–D09 below |
| Next action | Inspect Git, project files, package scripts and available tools. Preserve existing work. |

Update this table after each verified milestone or change of blocker. Append evidence to the verification log at the end. Keep exactly one current task.

## Execution protocol

1. Read [AGENTS.md](AGENTS.md), the current state and the active phase. Consult the relevant sections of [functional requirements](docs/FUNCTIONAL_REQUIREMENTS.md), [technical choices](docs/TECHNICAL_CHOICES.md) and [technical problems and solutions](docs/TECHNICAL_PROBLEMS_AND_SOLUTIONS.md) DESIGN.md and docs/DATABASE_SCHEMA.md 
2. Work sequentially, one phase at a time. Within a phase, complete independent tasks while a decision is pending. Ask for the specific decision before implementing behavior that depends on it. Continue through approved work without asking for routine confirmation.
3. Follow the verification levels in `AGENTS.md`. Use focused checks for small changes. For features, run `npx tsc --noEmit`, `npm run lint`, unit tests, `npm run build`, affected integration tests and Playwright workflows. Always run relevant RLS, Storage and role-boundary tests when permissions change. Run the full suite for a release candidate.
4. Mark a task `[x]` only after its checks pass. Keep failed, blocked and unverified items open. Record the failure, next action and evidence. Close a phase only after its tasks and completion gate pass. Review the diff and make a clean local Git commit per verified milestone in a Git repository.
5. Use synthetic data in development and testing. Follow the approval boundaries in `AGENTS.md`. No remote push, live resident data changes, destructive migrations, paid services or production deployment without explicit authorization. A completed roadmap does not authorize launch.

**Required Skills by Task:**
  - UI & layouts → invoke `$frontend-design` and `$react-best-practices`
  - Database, migrations & RLS → invoke `$supabase-best-practices` and `$security-threat-model`
  - Browser & viewport verification → invoke `$playwright-interactive`


## Scope and decisions

**Confirmed scope.** Build a modular-monolith PWA for **119 apartments** and **122 initial accounts**. Keep membership independent from account count. Use exactly `resident`, `security_guard`, `administrator` and `super_administrator`. All resident and staff interfaces, notifications, validation and authentication messages are in French. Keep technical documentation, code and database identifiers in English.

**Excluded.** No payment gateway, charge tracking, payment reminders, receipts, finance dashboards, financial reports or extra staff roles.

### Decision register

Record the approved choice and date here when each decision is made. A proposed option is a discussion point. Only the affected work depends on its resolution.

| ID | Pending decision | When needed |
| --- | --- | --- |
| D01 | Approve final mobile and desktop references. The five-color palette is established. | 2.1, before visual sign-off |
| D02 | Choose account invitation, identity verification, first super administrator setup and MFA recovery procedures. Confirm the actual staff allocation before live provisioning. | 4.1–4.4 and 11.1 |
| D03 | Approve complaint states, transition permissions, closure and any rejection or reopening path. | 5.1 |
| D04 | Approve visitor fields, validity window, cancellation cutoff, expiry and handling of visitors already inside. | 6.1 |
| D05 | Decide separately on resident access to past visits, document management, security incident reports and maintenance scheduling. | Deferred unless explicitly approved |
| D06 | Select the secondary urgent communication channel and who records follow-up. | 7.1, before enabling that channel |
| D07 | Decide retention and deletion periods for visitor records, complaints, files, audit logs and backups. | Before automated deletion or use of real data |
| D08 | Select hosting, region, domain, service plans, recovery objectives and operating responsibilities. | 10.1, before external provisioning |
| D09 | Approve pilot participants, duration, success criteria and fallback procedure. | 11.1, before invitations |

## Phase 1 — Foundation, tooling and project scaffold

- [ ] **1.1 Inspect the workspace.** Confirm the project root, existing Git state, runtime, lockfile and available scripts. Record what exists before creating anything. Preserve all specifications when scaffolding in a non-empty directory.
- [ ] **1.2 Initialize the application.** Set up Next.js App Router, React, strict TypeScript, Tailwind CSS, `shadcn/ui`, Supabase SSR (`@supabase/ssr`) and Playwright (`@playwright/test` with Chromium). Verify the chosen Next.js build configuration with `@serwist/next` early.
- [ ] **1.3 Separate environments.** Add `.env.example` with placeholders, ignore secrets and generated output, validate required configuration and separate local, test and production settings. Keep service-role and VAPID private keys server-only.
- [ ] **1.4 Establish module boundaries.** Organize accounts, apartments, complaints, visitors, announcements, notifications and guard workflows. Configure imports, shared validation, error handling and reusable authorization checks.
- [ ] **1.5 Set up verification.** Use the existing unit runner or Vitest if absent. Add a smoke test, local Supabase integration harness and Playwright configuration. Prepare GitHub Actions checks for lint, types, tests and production build without deployment or live credentials.

**Completion gate**

- [ ] **1.G** A clean local setup starts from documented commands. Lint, types, production build and smoke tests pass. Record tool versions, working commands and any CI checks still awaiting a remote run.

## Phase 2 — Design system and shared layouts

- [ ] **2.1 Create `DESIGN.md`.** Use approved references under D01. Define Midnight Navy, Warm Ivory, White, Muted Gold and Sage tokens, contrast, typography, spacing, 1 px borders, focus states and safe-area utilities. Use the configuration supported by the installed Tailwind version.
- [ ] **2.2 Build shared components.** Implement accessible buttons, inputs, dialogs, confirmations, toasts, status labels, navigation, tables, skeletons and photo previews. Provide reusable French loading, empty, error and success states where applicable.
- [ ] **2.3 Build role layouts.** Prioritize mobile for residents and guards and desktop for administrative roles. Support flexible intermediate widths, 44 × 44 CSS px touch targets, keyboard-aware forms and separated opposing actions. Avoid decorative gradients, glowing shadows and redundant cards.
- [ ] **2.4 Check real content constraints.** Use fictional Algerian names, long French labels, accented and Arabic text. Inspect focus order, safe-area padding, last-field visibility and 200% text zoom.

**Completion gate**

- [ ] **2.G** Review the shared layouts at 320 px wide, 390 × 844 and 1440 × 900 against D01. No cropped controls, hidden actions or unintended horizontal scrolling. Record the reviewed views.

## Phase 3 — Database, private storage and access policies

Follow DATABASE_SCHEMA.md (§1–§17) for exact column names, constraints, RLS policies, private Storage rules and acceptance tests DB01–DB18."

- [ ] **3.1 Model identity and turnover.** Version migrations for `apartments` (`building_code`, `floor_number`, `unit_number`), `profiles` (linked 1:1 to `auth.users` with `user_role` enum and `is_active` lifecycle instants), dated `apartment_memberships` (non-overlapping active intervals and composite identity key `(id, profile_id, apartment_id)`), append-only `audit_logs`, and allowlisted `system_settings`.
- [ ] **3.2 Model complaints, uploads and visits.** Define `complaint_categories`, `complaints` (composite membership FK and `idempotency_key`), `complaint_uploads` (private staging lifecycle), `complaint_attachments` (max 5 unique slots `1..5`, `<= 1920 px`), `complaint_messages`, `complaint_status_history` (monotonic `sequence_no`), `visitor_authorizations` (composite membership FK and half-open validity window), and append-only `visitor_events` (`UNIQUE(authorization_id, event_type)`). Leave undecided transition rules for D03 and D04.
- [ ] **3.3 Prepare notification infrastructure.** Define `announcements`, `announcement_recipients` (`(announcement_id, recipient_id)` snapshot), `notification_events` (single-source constraint and stable `event_key`), `notifications_inbox` (`UNIQUE(event_id, recipient_id)`, per-recipient `read_at`), `notification_preferences` (`(profile_id, topic)`), `push_subscriptions` (`subscription_ciphertext` and `endpoint_key`), and `push_delivery_jobs` (lease-guarded worker queue with `UNIQUE(event_id, subscription_id)`).
 applicable subscription.
- [ ] **3.4 Implement shared database operations.** Add foreign keys, uniqueness and date constraints, timestamps and indexes for frequent queries. Provide a transaction that writes a business event, its recipients, inbox entries and queued jobs together. Test rollback before connecting feature modules.
- [ ] **3.5 Enforce Row Level Security (RLS).** Deny access by default. Authorize reads and writes using trusted identity, active status, role, ownership and membership. Apartment ID alone cannot grant access to private data. Restrict privileged actions to verified MFA for both admin roles. Apply equivalent boundaries to Realtime.
- [ ] **3.6 Secure Storage.** Create private staging and `complaint-photos` storage. Restrict `storage.objects` by authenticated uploader during staging and authorized parent complaint access after processing. Prevent reading another account’s temporary files.
- [ ] **3.7 Seed local fixtures.** Create 119 synthetic apartments and test accounts for all four roles, including two residents of the same apartment, a former occupant and an inactive account. Seed repeatably in a disposable local database only.

**Completion gate**

- [ ] **3.G** Apply migrations to an isolated test database. Verify authorized operations and direct denial through database, Storage and Realtime policies. Prove occupant isolation, no privilege elevation, no guard access to photos and no partial notifications after rollback.

## Phase 4 — Authentication, accounts and session safety

- [ ] **4.1 Provision accounts.** Disable public registration. Implement D02 bootstrap and first login. Administrators create residents and assign memberships. Super administrators create staff, manage administrator roles and access approved system settings. Record sensitive changes in restricted audit logs.
- [ ] **4.2 Enforce MFA.** Implement enrollment, verification and approved recovery for both `administrator` and `super_administrator`. Require `aal2` on privileged server operations and database policies. Check the acting user before using credentials that bypass RLS.
- [ ] **4.3 Build French authentication and profiles.** Implement sign-in, protected routes, profile editing, linked apartment details, password changes and session management. Renew Supabase SSR sessions across tabs. Restore unsent drafts only to the same verified user.
- [ ] **4.4 Recover accounts safely.** Implement **Mot de passe oublié** with rate limits, single-use expiring links and uniform responses. Support verified staff-assisted resets without revealing passwords. Add **Révoquer les autres sessions** and audit recovery actions.
- [ ] **4.5 Handle sign-out and turnover.** Sign-out detaches the current device subscription and clears user-specific state. Deactivation immediately blocks access, ends memberships, revokes sessions and removes all subscriptions. Check revocation before token expiry and retry failed cleanup safely.

**Completion gate**

- [ ] **4.G** Test allowed and denied actions for all roles, both administrators without MFA, reused reset links, session renewal during editing, lost-device revocation and occupant replacement. A new occupant sees no former resident’s private records.

## Phase 5 — Complaints and photo processing

- [ ] **5.1 Define the complaint lifecycle.** Resolve D03 before enforcing transitions. Proposed path — *Soumise → Prise en charge → En cours de traitement → Résolue → Clôturée*. Record the previous state, new state, actor, time and reason. Keep rejection and reopening pending approval.
- [ ] **5.2 Build the resident workflow.** Collect category, location and description. Generate a unique reference and prevent duplicate submissions. Provide a private list, detail thread, responses and status timeline. Show success only after server confirmation.
- [ ] **5.3 Stage photos.** Enforce **5 photos per complaint** and **15 MB per original** on both client and server. Upload directly to private staging with scoped authorization and a stable `attachment_id`. Show previews, progress, removal and per-file retry. Preserve form text and successful uploads.
- [ ] **5.4 Process and serve photos.** Validate actual contents and bound processing resources. Apply orientation, remove EXIF/GPS, convert HEIC with a server fallback and encode JPEG/WebP with a maximum long edge of **1920 px**. Target **300–800 KB** without enlarging small images. Recheck attachment count atomically, remove abandoned staging files and use authenticated downloads for immediate revocation. Allow signed URLs only where expiry-based access is acceptable.
- [ ] **5.5 Build the administration queue.** Add desktop search, filters, pagination, prioritization, responses and authorized status changes. Refresh open views through Realtime. Use the Phase 3 transaction for complaint updates and notify only eligible recipients.

**Completion gate**

- [ ] **5.G** Test a sixth file, an oversized original, rotated HEIC, GPS removal, repeated retries, simultaneous submissions and invalid transitions. Verify the correct timeline and notification recipient. Deny other residents, guards and deactivated accounts access to the photos.

## Phase 6 — Visitor authorizations and guard workflows

- [ ] **6.1 Define visit rules.** Resolve D04. Proposed path — *Attendu → Entré → Sorti*, with cancellation or expiry before arrival. Validate time windows on the server and display local dates and times for Algiers. Define departure handling if a visit expires after entry.
- [ ] **6.2 Build resident declarations.** Capture the approved visitor details and expected date/time. Show current authorizations and allow eligible cancellations. Notify the guard audience of declarations and cancellations using the Phase 3 transaction. Keep past-visit browsing subject to D05.
- [ ] **6.3 Build the mobile and tablet guard view.** Provide expected visits, search by name or apartment, validity, last refresh time, guard instructions and clearly separated arrival and departure buttons. Show only information needed for the current duty. Mark live verification unavailable when the server cannot confirm it.
- [ ] **6.4 Record transitions atomically.** Recheck role, time and current authorization in the same transaction that records the event. Reject a cancelled pass, duplicate arrival, premature departure or repeated departure. Prevent two guards from recording the same transition.
- [ ] **6.5 Add administration monitoring.** Provide a read-only view of declarations and arrival/departure events within the approved access and retention boundaries. Keep this operational view separate from optional resident history.

**Completion gate**

- [ ] **6.G** Test cancellation racing with entry, two simultaneous arrival attempts, expiry, a blocked stale verification and a complete arrival/departure on narrow screens. Confirm exactly one event per valid transition and zero guard access to unrelated records.

## Phase 7 — Announcements, durable inbox and PWA

- [ ] **7.1 Publish announcements.** Support individual, selected and collective recipients for general information, scheduled maintenance notices, water or electricity interruptions and emergency alerts. Include guard instructions. For urgent follow-up, record actor, channel and time under D06. Do not send external messages without authorization.
- [ ] **7.2 Connect every event source.** Commit announcement, complaint and visitor events with the correct inbox entries and delivery jobs. Inbox entries must exist even with push disabled. Dispatch only committed jobs. Never count push acceptance as a read.
- [ ] **7.3 Build the worker.** Configure VAPID keys and `web-push`. Claim jobs safely, retry temporary failures with bounded backoff, retire expired subscriptions, log failures and prevent duplicate inbox rows. Renew device subscriptions when permitted. Keep lock-screen text generic and check permissions again on deep links.
- [ ] **7.4 Implement the inbox.** Show chronological history, unread count and mark-as-read across devices. Add **Paramètres de notification**, preferences, subscription health and **Envoyer une notification test**. Distinguish request acceptance from confirmed receipt.
- [ ] **7.5 Configure the PWA.** Add the App Router manifest, icons and iOS Safari **Ajouter à l'écran d'accueil** guide. Use `@serwist/next` for versioned static assets only. Exclude authenticated responses, profiles, visitor data and complaint photos. Keep essential resident workflows usable in a browser without installation or push permission.
- [ ] **7.6 Protect updates.** Detect waiting workers and offer **Mettre à jour / Plus tard**. Coordinate open tabs, defer activation during edits or uploads and invalidate obsolete caches selectively. Recover damaged assets without reload loops.

**Completion gate**

- [ ] **7.G** Replay a publication for three recipients, one with push disabled, plus an excluded account. Verify one inbox row each for the intended three, none for the fourth and independent read states. Test failed jobs, subscription expiry, sign-out privacy, a multi-tab update during upload and recovery from a missing cached script.

## Phase 8 — Resident and administration dashboards

- [ ] **8.1 Assemble the resident home screen.** Show a personalized greeting, apartment information, recent addressed announcements, unread count, active complaints and expected visitors. Link to reporting, visitor declaration and profile management.
- [ ] **8.2 Assemble the administration workspace.** Connect resident accounts, apartment assignments, complaints, visitor monitoring, announcements and targeted notifications. Limit administrative activity and settings to authorized roles. Give super administrators dedicated staff-management controls.
- [ ] **8.3 Compute operational statistics.** Derive apartment occupancy, active residents, complaints by approved status, today's expected visitors and visitors currently inside from authorized records. Define each metric, avoid counting an apartment twice and link totals to matching filtered lists.
- [ ] **8.4 Validate integrated navigation.** Use application queries with synthetic test data. Exercise loading, empty, error, retry and success states. Confirm that refreshing, switching accounts and following a notification never reveals a previous user's dashboard.

**Completion gate**

- [ ] **8.G** Compare dashboard totals with seeded records, including shared apartments and cancelled visits. Complete the report-to-response and declaration-to-departure workflows across roles. Verify that the guard lands on the guard interface and no financial modules appear.

## Phase 9 — Security, accessibility and performance audit

- [ ] **9.1 Run regression tests.** Execute the complete release suite in `AGENTS.md`. Map all 19 acceptance checks in `TECHNICAL_PROBLEMS_AND_SOLUTIONS.md` to test results or explicit open items. Retain reproducible Playwright tests for all four roles.
- [ ] **9.2 Review authorization and privacy.** Inspect route handlers, server actions, database functions, migrations, RLS, Storage, Realtime, logs and environment variables. Verify both MFA boundaries, account revocation and absence of `SUPABASE_SERVICE_ROLE_KEY` and VAPID private keys from client output. Review security headers and dependencies. If available, use `$security-best-practices` to supplement the review. Document equivalent checks if unavailable.
- [ ] **9.3 Inspect accessibility.** Run Playwright at 320 px wide, 390 × 844 and 1440 × 900. Verify focus, keyboard navigation, 200% zoom, contrast, touch targets and error announcements. Separately test physical devices for camera uploads, soft keyboard behavior, push and updates.
- [ ] **9.4 Measure performance.** Use an isolated dataset representing 119 apartments and 122 initial accounts. Measure dashboard queries, concurrent guard actions, five-photo processing and an announcement to all eligible recipients. Record load assumptions, response times, failure counts and delivery backlog. Tune slow queries and retest.

**Completion gate**

- [ ] **9.G** Publish a test summary with evidence, defects and retest results. Keep required checks open until verified. Resolve critical access, data-loss and workflow failures. Confirm zero unexpected console errors in tested workflows.

## Phase 10 — Deployment preparation, monitoring and backups

- [ ] **10.1 Prepare the target environment.** Resolve D07 and D08. Document hosting, HTTPS, region, domain, environment separation, authorized redirect URLs, email delivery, push worker scheduling, image processing limits and secret ownership. Use an isolated staging environment and synthetic data.
- [ ] **10.2 Prepare operational monitoring.** Track application errors, failed logins, processing failures, worker retries and queue age. Redact personal data and secrets. Assign alert owners and simulate a failed job without contacting residents.
- [ ] **10.3 Rehearse recovery.** Back up database records and private objects separately. Restore both into an isolated environment. Verify attachment links, access policies and membership history. Compare measured recovery time and recoverable data with D08 targets.
- [ ] **10.4 Rehearse release and rollback.** Document migration order, backup checkpoint, worker activation, cache compatibility, smoke tests and rollback triggers. Rehearse on staging. Record the last working build and procedures for handling incompatible schema changes without destructive resets.

**Completion gate**

- [ ] **10.G** A second operator can follow the release notes, locate alerts and reproduce the restore and rollback checks. Record evidence and unresolved operational risks. Production remains untouched.

## Phase 11 — Pilot and production readiness

- [ ] **11.1 Prepare the pilot.** Confirm D09 and all decisions required for the pilot. Prepare French onboarding, guard fallback instructions, support contacts and a feedback log. Obtain explicit approval before inviting participants, using live data or deploying to production.
- [ ] **11.2 Run an internal rehearsal.** Proposed cohort — 3–5 authorized testers. Exercise all four roles with synthetic accounts. Verify account recovery, complaint photos, cancelled visitor access, targeted announcements and update recovery.
- [ ] **11.3 Run the approved resident pilot.** Proposed cohort — 10–15 participating residents. Record task completion, missed notifications, support requests and blocking issues. Avoid collecting unnecessary personal details. Fix defects and rerun affected tests.
- [ ] **11.4 Prepare the launch decision.** Review D09 results, the approved 122-account allocation, outstanding risks, monitoring coverage, recovery evidence and support ownership. Record a go or hold recommendation and the named decision maker. Re-run release checks against the exact candidate.

**Completion gate**

- [ ] **11.G** Record the pilot outcome and readiness decision with supporting evidence. Keep the release on hold if required checks fail. A production rollout requires a separate explicit authorization.

## Verification log

Append one row per verified milestone or blocker. Use short evidence references and no resident information. Record the local commit reference when available. Leave this table empty until work begins.

| Date | Task or gate | Checks and evidence | Result or blocker | Commit | Next action |
| --- | --- | --- | --- | --- | --- |
