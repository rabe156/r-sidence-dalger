# AGENTS.md — Résidence d'Alger

## 1. Project & Scope

Production-grade Progressive Web Application (PWA) for **Résidence d'Alger** (**119 apartments**, **122 initial accounts**) built as a modular monolith.

- **Four Exact Roles** — `resident`, `security_guard`, `administrator`, `super_administrator`. Treat the initial counts as planning figures. Do not hard-code a one-to-one relationship between residents and apartments.
- **UI & Code Language** — Write all user-facing UI labels, validation messages, authentication emails, notifications and accessibility text in **French**. Preserve accents, apostrophes, spaces and Arabic characters in Algerian names and addresses. Keep source code, database identifiers and technical docs in **English**.
- **Scope Discipline** — Implement strictly what is specified in the current `PLAN.md` task and `docs/FUNCTIONAL_REQUIREMENTS.md`. **Never** build payment gateways, monthly charge or payment tracking, payment reminders, receipts, financial dashboards, financial reports or extra staff roles. Leave features marked pending validation unimplemented until explicitly approved.

### Startup and documentation

1. Read the current request, applicable agent instructions and active `PLAN.md` item. In a Git repository, inspect `git status --short` and recent commits. Preserve unrelated edits and resume from the last verified state.
2. Inspect existing modules, tests and relevant documentation before editing. Avoid repeating finished work. If `PLAN.md` is missing, use the explicit request as the task and start a minimal root checklist when implementation begins.
3. Consult only the relevant sections below. For each missing `docs/` path, check for the same filename at the repository root. Keep one authoritative copy.

| File | Responsibility |
| --- | --- |
| `AGENTS.md` | Agent behavior, engineering rules and verification |
| `docs/FUNCTIONAL_REQUIREMENTS.md` | Product scope, roles and business workflows |
| `docs/TECHNICAL_CHOICES.md` | Architecture and technology decisions |
| `docs/TECHNICAL_PROBLEMS_AND_SOLUTIONS.md` | Detailed safeguards and acceptance tests |
| `DESIGN.md` | Visual tokens, components and interaction patterns |
| `PLAN.md` | Current task, dependencies, progress and next steps |
| `docs/DATABASE_SCHEMA.md` | PostgreSQL tables, constraints, atomic operations, RLS matrix and DB tests |


Use the latest explicit project decision when documents disagree. Flag any remaining conflict that affects scope, data integrity or permissions. Ask for clarification only when the work depends on an unresolved decision. Never silently weaken security or treat an example as an approved feature.

## 2. Technology Stack & Commands

- **Stack** — Next.js (App Router), React, strict TypeScript, Tailwind CSS, `shadcn/ui`, Supabase (Auth, PostgreSQL, Private Storage, Realtime), `@serwist/next` + VAPID `web-push`, Playwright.
- **Unit tests** — Use the existing test runner. Prefer Vitest for new unit and business-logic tests if no runner exists. Avoid duplicate test frameworks.
- **Commands** — Check `package.json`, the lockfile, installed tooling and local configuration before running these commands. Use the repository's equivalent script when one exists.

| Purpose | Command |
| --- | --- |
| Development server | `npm run dev` |
| Lint | `npm run lint` |
| Type checking | `npx tsc --noEmit` |
| Unit tests, when Vitest is configured | `npx vitest run` |
| End-to-end workflows | `npx playwright test` |
| Production build without deployment | `npm run build` |
| Rebuild a disposable local database only | `npx supabase db reset` |

**Database reset safety** — A reset discards data. Confirm the target is an isolated, disposable local development database containing only synthetic fixtures. Never use reset as a routine validation step. Never target a linked, remote, staging or production database with this command. If the target is uncertain, skip the reset and report why.

## 3. Architecture & Security Rules

- Model `apartments` (119 units), `profiles` and `apartment_memberships` separately so occupant turnover never alters apartment records or transfers private history to a new resident.
- Organize features into isolated domain modules (`accounts`, `apartments`, `complaints`, `visitors`, `announcements`, `notifications`, `guard`) with version-controlled SQL migrations. Share visitor rules across the guard and administration interfaces.
- **Code quality** — Keep components focused. Separate presentation, business rules and data access. Centralize validation and permission checks. Reuse existing components. Avoid unjustified `any`, unnecessary dependencies, duplicated logic, unrelated refactors and speculative abstractions.
- **Database changes** — Add migrations for schema, constraints, indexes and access policies. Preserve applied migration history. Validate changes with synthetic data. Never ship placeholder behavior or fake success responses.

### Authorization

**Disable public self-registration** in Supabase Auth. Provision accounts only via authorized server actions. Administrators create residents. Super administrators create staff and administrator accounts.

Enforce permissions on every protected server action, route handler and data operation. Enable PostgreSQL Row Level Security (RLS) on exposed tables and define read and write policies. Verify active account status, role, ownership and current membership as applicable. Never trust client-supplied role or owner IDs. Apply equivalent restrictions to Realtime and Storage.

- `resident` — Submit and track own complaints and attachments, declare and cancel own visitors, view linked apartment details and addressed announcements, manage permitted profile fields and mark own notifications as read. No role or membership changes.
- `security_guard` — Read active visitor authorizations and guard instructions, verify visits and record arrivals and departures. Zero access to complaints, private complaint photos or account management.
- `administrator` — Manage residents, apartments, complaints, visitors and communications. Cannot elevate privileges, assign staff roles or manage administrators.
- `super_administrator` — Full system and administrator management, including staff provisioning and authorized role assignments.

**Require verified 2FA (MFA) for both `administrator` and `super_administrator`** before privileged actions. Enforce `aal2` at the server and database policy layers. For operations using credentials that bypass RLS, explicitly verify the acting user's authorization and MFA before invoking the privileged client.

### Privacy, turnover and revocation

- **Private Storage Buckets** — Keep complaint photos private with `storage.objects` RLS policies tied to parent complaint access. Use authenticated downloads with fresh authorization when revocation must be immediate. Use short-lived signed URLs only where access until expiry is acceptable. Never call `getPublicUrl()` for private files.
- **Account Turnover & Revocation** — Immediately block a departing occupant's access and end active apartment memberships. Revoke sessions and remove push subscriptions. Check current account and session validity for protected operations requiring immediate denial, even before token expiry. Retry failed cleanup without reopening access.
- **Audit logs** — Record account lifecycle and privileged actions with actor, target, action, timestamp and outcome. Restrict access and exclude credentials, tokens and private image data.
- **Secrets** — Keep `SUPABASE_SERVICE_ROLE_KEY`, VAPID private keys and other secrets server-only. Never expose them in client bundles, commits, test fixtures, logs or screenshots.

## 4. Core Implementation Safeguards

Follow `docs/TECHNICAL_PROBLEMS_AND_SOLUTIONS.md` for detailed acceptance criteria.

- **Notifications** — Persist every notification in a PostgreSQL inbox table with `UNIQUE(event_id, recipient_id)` and per-recipient `read_at`. Save the event, recipients and queued delivery jobs in one transaction. Send Web Push only after commit. Retry delivery without duplicating inbox entries. Keep lock-screen payloads generic. Provide history, unread counts and a **Paramètres de notification** view with a **Tester les notifications** button. Renew subscriptions when permitted and detach them on sign-out. Keep the inbox usable when push is disabled.
- **Sessions & Drafts** — Maintain Supabase SSR session renewal without losing in-memory form drafts. Restore drafts only for the same verified account. Support rate-limited password resets with single-use expiring links, verified administrator-assisted recovery and lost-device session revocation. Never expose or choose a resident's password.
- **Photo Uploads** — Enforce a maximum of **5 photos per complaint** and **15 MB per original file** on the client and server. Upload originals directly to private staging storage using scoped authorization. Avoid sending large originals through Server Actions. Verify actual file contents and enforce processing limits before attachment. Correct orientation, strip EXIF/GPS metadata and convert HEIC with a server fallback. Encode JPEG or WebP at **≤ 1920 px** on the longest side. Target **300–800 KB** without enlarging smaller files or sacrificing legibility. Show per-photo progress and retry failed items without duplicates or lost text. Clean up abandoned uploads.
- **PWA & Offline Safety** — Use `@serwist/next` for versioned static assets only. **Never cache authenticated API responses, complaint photos, visitor lists or profile pages.** Verify visitor authorizations live against the server. Show verification as unavailable when offline. Recheck validity before recording an arrival and prevent duplicate arrival or departure records.
- **Updates** — Detect waiting service workers and prompt with **Mettre à jour / Plus tard**. Protect unsaved drafts and pending uploads across tabs before activating an update. Invalidate obsolete caches selectively and recover from damaged assets without repeated reloads. Provide an iOS Safari **Ajouter à l'écran d'accueil** guide.
- **Mobile & Accessibility** — Support **320–390 px mobile** for residents and guards and **1440 px desktop** for administration, with fluid layouts between and beyond those widths. Use touch targets of at least **44 × 44 CSS px**, separated opposing actions, safe-area insets, keyboard-aware forms, visible focus, accessible labels and readable content at **200% text zoom**.

## 5. UI & Anti-Slop Design Standards

- Follow `DESIGN.md` tokens strictly — **Midnight Navy, Warm Ivory, White, Muted Gold and Sage**. Where the design file is absent, reuse existing tokens and report unresolved design choices.
- Design mobile-first for residents and guards and desktop-first for administration. Prioritize the next action in each real workflow.
- **No AI slop** — Zero decorative gradients, glowing drop shadows, emoji icons, generic SaaS hero grids or redundant helper copy. Avoid excessive cards, nested containers, oversized corner radii and unnecessary animations.
- Use 1 px hairline borders, consistent spacing, aligned controls, restrained typography, a consistent icon library and concise French microcopy.
- Use realistic, entirely fictional Algerian residential data. Keep actual resident information out of demos, screenshots and test fixtures.
- Implement explicit **loading, empty, error and success states** wherever applicable. Preserve form input on validation errors and wait for server confirmation before showing success.
- Visually inspect significant UI changes. Verify long names, enlarged text, keyboard focus and the last action on each form. Report physical-device checks separately from emulated viewport tests.

## 6. Continuity, Quota-Saving & Definition of Done

### Autonomy and restrictions

Work independently within the approved task. Edit relevant files, add justified project dependencies, run local services and tests, fix errors, refactor affected code, update documentation and create local milestone commits when working in a Git repository.

**Require explicit human approval** before changing the approved stack or scope, introducing paid services, weakening security, changing production credentials, deploying to production, running destructive migrations or modifying live resident data. Keep local commits separate from remote publication. Do not push without authorization.

### Debugging and context efficiency

- Prefer targeted searches, relevant file sections and concise failure logs. Avoid re-reading unchanged files, printing large generated outputs or rewriting unrelated code.
- Reproduce a failure, inspect evidence, identify the cause, apply a focused correction and rerun the failing check plus relevant regression tests. Change approach when repeated attempts fail.
- Never suppress errors, skip failing assertions or relax access rules to obtain a passing result. Report blocked checks and unresolved issues explicitly.

### Verification by change type

Use the most demanding applicable level. Run affected authorization and privacy tests regardless of change size.

| Change | Required verification |
| --- | --- |
| Documentation only | Check paths, consistency, Markdown structure and requested content. |
| Small code or UI change | Run targeted lint and regression checks, type-check affected TypeScript and inspect changed UI. |
| Feature or cross-module change | Run full lint, type checks, unit tests, production build, affected integration and Playwright workflows, plus relevant RLS, Storage and role-boundary tests. |
| Release candidate | Run the complete build, lint, type, unit, integration, access-control, accessibility and Playwright suites. Check update recovery and document physical-device results. |

For feature and release checks, require `npx tsc --noEmit` and `npm run lint` to pass with zero errors. Exercise relevant workflows at **390 × 844**, **320 px wide** and **1440 × 900** in Playwright with zero unexpected console errors. Use `$playwright-interactive` for visual debugging when available. Keep reproducible tests in the repository.

For authorization changes, test permitted actions and denied access through the UI, API, database and private storage as applicable. Cover two separate residents, a guard, both administrator roles, missing MFA and a deactivated account.

### Completion and handoff

1. Compare the result with the task and its acceptance criteria. Record commands run and outcomes. Keep an item open if a required check fails or cannot run.
2. Mark verified subtasks `[x]` in root `PLAN.md`. Record blockers, unverified edge cases and the next actionable step. Keep entries short enough for a fresh Codex thread to resume.
3. Review the diff. Make one clean local Git commit per coherent, verified milestone. Stage only relevant changes. Preserve unrelated work and never commit secrets or real resident data.
4. Summarize what changed, what passed and what remains unverified. Never claim a test, commit or deployment happened without evidence.
