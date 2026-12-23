# DATABASE_SCHEMA.md — Résidence d'Alger

**PostgreSQL and Supabase design specification** · 20 application tables · 119 apartments · 122 initial accounts

This is a design for migration authors and reviewers. The SQL fragments illustrate constraints and operations. They do not form a deployable migration.

| Project reference | Responsibility |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Engineering, permission and verification rules |
| [PLAN.md](PLAN.md) | Implementation order, acceptance gates and open decisions |
| [FUNCTIONAL_REQUIREMENTS.md](FUNCTIONAL_REQUIREMENTS.md) | Product scope and role boundaries |
| [TECHNICAL_CHOICES.md](TECHNICAL_CHOICES.md) | Supabase, Next.js and PWA integration |
| [TECHNICAL_PROBLEMS_AND_SOLUTIONS.md](TECHNICAL_PROBLEMS_AND_SOLUTIONS.md) | Failure handling and acceptance tests |
| [DESIGN.md](DESIGN.md) | French labels, status presentation and local formatting |

| Tables | Operations | Verification |
| --- | --- | --- |
| [Accounts and apartments](#3-identity-occupancy-and-administration) | [Integrity](#8-integrity-constraints) | [Migration order](#15-migration-order) |
| [Complaints and photos](#4-complaints-and-photographs) | [Access matrix](#10-rls-and-permission-matrix) | [Fixtures](#16-synthetic-fixtures) |
| [Visitors](#5-visitor-management) | [Storage](#11-private-storage) | [Acceptance tests](#17-database-acceptance-tests) |
| [Notifications](#6-announcements-and-notifications) | [Transactions](#13-transactional-operations) | [Relationships](#7-entity-relationship-diagram) |

## 1. Principles and conventions

Keep the physical apartment, authenticated person and period of occupancy separate. A new resident receives a new membership and cannot inherit private records. A second resident in the same apartment has a separate inbox and complaint history. Account counts are planning figures, with no database cap or assumed staff allocation.

- Use English identifiers and stored codes. Render labels in French. Preserve French diacritics and Arabic script. Store instants as `timestamptz` and display them in `Africa/Algiers`.
- Use the `public` schema for the 20 application tables. Keep privileged helpers in a non-exposed schema. Supabase owns `auth.users`, `auth.sessions` and `storage.objects`. Do not recreate managed tables.
- Enable RLS in the same migration as each table. Deny anonymous access. Start with no client grants and add the minimum required by §10. Never put secrets, reusable reset links, raw tokens or image bytes in application tables.
- Exactly four application roles. No finance modules, payments, charges, reminders, receipts or extra staff roles. No separate architecture, security or user-flow documents are needed.

### How to read the data dictionary

Columns are required unless marked **nullable**. A generated ID is a UUID primary key with `DEFAULT gen_random_uuid()`. Unless a table states otherwise, foreign keys use `ON DELETE RESTRICT`. Plain text identifiers and user-entered content must be nonblank after trimming.

- **Created** adds `created_at timestamptz NOT NULL DEFAULT now()`.
- **Tracked** adds Created and `updated_at timestamptz NOT NULL DEFAULT now()`, refreshed by a database trigger on every change.
- **Request key** is a caller-stable UUID retained across retries. Scope uniqueness to the authenticated actor and operation. A replay with different business data is a conflict.
- A table row grouping several field names applies the listed type to each field. Lifecycle timestamps have no automatic default unless specified.

### Decisions still requiring confirmation

| Decision | Implementation boundary |
| --- | --- |
| D02 · Accounts | Confirm activation, bootstrap, identity verification and MFA recovery. Membership types are proposed. Never infer ownership or assign it by default. |
| D03 · Complaints | Confirm transitions, closure, rejection and reopening before fixing workflow values in migrations. |
| D04 · Visits | Confirm required visitor fields, validity windows, cancellation cutoff and treatment of visits already inside. |
| D05 · Optional features | Resident browsing of past visits, documents, incident reports and maintenance scheduling remain deferred. A maintenance announcement is permitted. |
| D06 · Urgent follow-up | Select a channel and responsible operator before external delivery. |
| D07 · Retention | Approve retention and erasure periods before real data or automated deletion. |
| Numbering | Use the roadmap's building, floor and unit key. Confirm whether building and unit alone must also be unique. |

## 2. Enums and lifecycle codes

Use a closed enum for the four roles. Use named enums or checked text for stable technical values. Keep pending business states provisional until their decision is recorded. A permitted value alone does not authorize a transition.

| Type | Stored values |
| --- | --- |
| `user_role` | `resident`, `security_guard`, `administrator`, `super_administrator` |
| `membership_type` | Proposed — `owner_occupant`, `tenant`, `household_member`. No privilege is derived from this field. |
| `complaint_status` | D03 — `submitted`, `acknowledged`, `in_progress`, `resolved`, `closed` |
| `complaint_priority` | `low`, `normal`, `high`, `urgent` |
| `upload_status` | `pending`, `processing`, `ready`, `failed`, `attached`, `expired` |
| `visitor_status` | D04 — `expected`, `entered`, `exited`, `cancelled`, `expired` |
| `visitor_event_type` | D04 — `entry`, `exit` |
| `announcement_category` | `general_information`, `scheduled_maintenance`, `utility_interruption`, `emergency_alert` |
| `announcement_audience` | `all_residents`, `selected_apartments`, `individual_profiles`, `security_guards` |
| `notification_topic` | `announcement`, `complaint`, `visit` |
| `push_job_status` | `queued`, `processing`, `sent`, `failed`, `retired` |

For example, `in_progress` displays as *En cours de traitement* and `entered` as *Entré*. Keep the localization map in the UI. A push job marked `sent` means the provider accepted it. Only the recipient can mark an inbox entry read.

## 3. Identity, occupancy and administration

### 3.1 `apartments`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| building_code, unit_number | text | Normalize whitespace and case. Keep unit numbers as text to preserve leading zeros. |
| floor_number | integer | Use the approved physical floor numbering. |
| created_at | timestamptz | Created |

Unique on `(building_code, floor_number, unit_number)`. Compute the French display label from canonical fields. Include floor where needed to distinguish units. Determine occupancy from active memberships, never from a cached tenant name.

### 3.2 `profiles`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | PK and FK to `auth.users.id`. No generated default. |
| role | user_role | Default `resident`. Only trusted provisioning can assign privileges. |
| full_name | text | Required display name |
| phone | text | Nullable, normalized and validated |
| is_active | boolean | Default false until provisioning succeeds |
| created_by, deactivated_by | uuid | Nullable FKs to profiles. Allow a documented system bootstrap actor. |
| activated_at, deactivated_at | timestamptz | Nullable lifecycle instants |
| created_at, updated_at | timestamptz | Tracked |

Active requires an activation time and no deactivation time. Deactivation requires a recorded actor or audited system operation. Block direct changes to roles, lifecycle fields and ownership. Supabase Auth owns sign-in identifiers, passwords and MFA factors.

### 3.3 `apartment_memberships`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| apartment_id | uuid | FK to apartments |
| profile_id | uuid | FK to profiles. Require resident role at assignment. |
| membership_type | membership_type | Nullable until verified under D02 |
| started_at | timestamptz | Default now. Begin only when the assignment takes effect. |
| ended_at | timestamptz | Nullable. When present, must be later than started_at. |
| created_by | uuid | FK to profiles |
| ended_by | uuid | Nullable FK to profiles |
| end_reason | text | Nullable. Require a reason and actor when ended. |

Use half-open intervals. An active membership has started and has no end. Future occupancy scheduling is outside the baseline. Do not overwrite the resident, apartment or start time on turnover. Enforce membership consistency and no overlapping intervals for the same person and apartment under §8.

### 3.4 `audit_logs`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| actor_id, target_profile_id | uuid | Nullable FKs to profiles for system actions or non-person targets |
| entity_type | text | Allowlisted resource type |
| entity_id | uuid | Nullable for non-UUID targets. Store an approved setting key in metadata where needed. |
| request_id | uuid | Correlates actions in the same request. May repeat. |
| action | text | Stable code such as `account.deactivated` |
| outcome | text | `success`, `denied` or `failure` |
| metadata | jsonb | Default empty object. Allowlist safe fields and impose a size limit. |
| created_at | timestamptz | Created |

Append through trusted code. Reject routine updates and deletions. The entity pointer spans several tables and is not a generic foreign key. Do not record full request bodies, photos, credentials or push endpoints. Record a failed attempt outside the transaction that rolled back.

### 3.5 `system_settings`

| Column | Type | Rules |
| --- | --- | --- |
| key | text | Primary key from an approved list |
| value | jsonb | Validate against the schema for this key |
| updated_by | uuid | FK to profiles. Super administrator with verified MFA. |
| updated_at | timestamptz | Default now, refreshed on change |

Store only approved nonsecret settings. Reject unknown keys. Audit changes without copying sensitive values.

## 4. Complaints and photographs

### 4.1 `complaint_categories`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| slug | text | Unique stable English key such as `plumbing` |
| label_fr | text | French label such as *Plomberie* |
| is_active | boolean | Default true. Inactive categories remain visible on historical records. |
| sort_order | integer | Default 0 |

### 4.2 `complaints`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| reference_code | text | Unique, assigned on the server using a concurrency-safe sequence. Example `REC-2026-0014`. |
| apartment_id, created_by, membership_id | uuid | One composite FK to the matching membership under §8 |
| category_id | uuid | FK to complaint_categories. Require active category on creation. |
| location_detail, description | text | Required and bounded |
| status | complaint_status | Proposed initial value `submitted` |
| priority | complaint_priority | Default `normal`. Managed by authorized administration. |
| idempotency_key | uuid | Request key. Unique with created_by. |
| archived_at | timestamptz | Nullable |
| archived_by | uuid | Nullable FK to profiles. Present exactly when archived_at is present. |
| created_at, updated_at | timestamptz | Tracked |

Never change the creator or membership after submission. Record every status change in the same transaction as its history and notification. Archive independently of resolution or closure. Derive resolution and closure times from history.

### 4.3 `complaint_uploads`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Stable attachment UUID allocated before upload and reused on retry |
| uploaded_by | uuid | FK to profiles |
| draft_id | uuid | Groups the current user's pending files for a single submission |
| storage_path | text | Unique server-assigned key in private `complaint-staging` |
| original_mime_type | text | Nullable until inspected. HEIC originals are permitted. |
| original_size_bytes | integer | Nullable until verified. Enforce positive size and 15 MB maximum. |
| processing_status | upload_status | Default `pending` |
| error_code | text | Nullable sanitized failure code |
| expires_at | timestamptz | Required, later than creation. Configure lifetime under D07. |
| processed_at | timestamptz | Nullable until processing finishes |
| created_at, updated_at | timestamptz | Tracked |

Use a private, deterministic processed-object key derived from the upload ID. Only the processing service may mark a file ready after verifying the output. Original metadata is independent of final dimensions and format. The staged record may be purged after finalization according to D07.

### 4.4 `complaint_attachments`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | PK copied from the verified upload ID. No permanent FK to temporary data. |
| complaint_id | uuid | Required FK to complaints |
| uploaded_by | uuid | FK to profiles. Verify against the parent creator and staged owner. |
| storage_path | text | Unique key in private `complaint-photos` |
| mime_type | text | `image/jpeg` or `image/webp` |
| file_size_bytes | integer | Positive. Aim for 300–800 KB while preserving legibility. |
| width_px, height_px | integer | Each between 1 and 1920 inclusive |
| position | smallint | 1 through 5, unique within the complaint |
| created_at | timestamptz | Created |

The bucket is fixed by the table. The required parent and five unique slots enforce the maximum even during concurrent inserts. Do not use an unprotected count-then-insert check.

### 4.5 `complaint_messages`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| complaint_id | uuid | FK to complaints |
| sender_id | uuid | FK to profiles. Derive from verified identity. |
| body | text | Nonblank, length bounded |
| idempotency_key | uuid | Request key. Unique with sender_id. |
| created_at | timestamptz | Created |

Residents read responses on their own complaint. Administration writes replies. Resident follow-up posting requires an approved workflow. Readers must pass the parent complaint policy on every request.

### 4.6 `complaint_status_history`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| complaint_id | uuid | FK to complaints |
| sequence_no | integer | Positive, unique per complaint. Allocate while holding the parent lock. |
| previous_status | complaint_status | Nullable only on the initial entry |
| new_status | complaint_status | Must differ from the previous state |
| changed_by | uuid | FK to profiles |
| operation_id | uuid | Stable request key, unique per complaint. Reuse for retries. |
| reason | text | Nullable unless the approved transition requires it |
| created_at | timestamptz | Created |

Append the initial state at sequence 1. Restrict direct edits and parent deletion. Limit reasons displayed to residents to information intended for them.

## 5. Visitor management

The following two tables complete the visitor section from the roadmap. D04 controls the final fields and transitions. The baseline represents one visit per authorization. Never collect identity documents or unrelated visitor details by default.

### 5.1 `visitor_authorizations`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| apartment_id, created_by, membership_id | uuid | Composite FK to the matching membership under §8 |
| visitor_name | text | Required name for guard lookup |
| valid_from, valid_until | timestamptz | Required. End must follow start. Use a half-open window. |
| status | visitor_status | Proposed initial value `expected` |
| cancelled_at | timestamptz | Nullable. Required only for a cancellation. |
| cancelled_by | uuid | Nullable FK to profiles. Pair with cancelled_at. |
| idempotency_key | uuid | Request key. Unique with created_by. |
| created_at, updated_at | timestamptz | Tracked |

The guard sees only the minimum details for expected visitors on duty and people still inside. Check server time and current eligibility at entry even if an expiry job is late. A visitor already inside stays eligible for departure recording under the approved D04 rule. Never turn an expiry into a fictional departure.

### 5.2 `visitor_events`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| authorization_id | uuid | FK to visitor_authorizations |
| event_type | visitor_event_type | One `entry` and at most one `exit` per authorization |
| recorded_by | uuid | FK to profiles. Derive from the authenticated guard. |
| idempotency_key | uuid | Request key. Unique with recorded_by. |
| occurred_at | timestamptz | Server time captured after obtaining the authorization lock |

Use `UNIQUE (authorization_id, event_type)` for the proposed single-entry model. The event log is append-only. A transaction must prevent exit before entry. Residents can view their own current declarations. Historical resident browsing stays disabled until D05. Administration can monitor permitted records read-only.

## 6. Announcements and notifications

Resolve the audience at publication. An apartment selection becomes a snapshot of eligible profile IDs, so later move-ins never gain access to the previous audience’s private announcements. Each recipient gets an inbox record independent of device ownership.

### 6.1 `announcements`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| published_by | uuid | FK to profiles. Authorized administrator with MFA. |
| category | announcement_category | Approved content category |
| audience | announcement_audience | Targeting mode used to create recipient rows |
| title, body | text | French content, nonblank and bounded |
| idempotency_key | uuid | Request key. Unique with published_by. |
| published_at | timestamptz | Server publication time, default now |
| archived_at | timestamptz | Nullable |

Treat published content as a snapshot. For urgent follow-up, log approved channel, actor, time and outcome against the announcement ID in audit_logs. D06 governs external communication.

### 6.2 `announcement_recipients`

| Column | Type | Rules |
| --- | --- | --- |
| announcement_id | uuid | FK to announcements |
| recipient_id | uuid | FK to profiles |
| created_at | timestamptz | Created |

Composite PK `(announcement_id, recipient_id)`. Deduplicate profiles across selected apartments. Recheck active account and authorized audience at read time. An address change must never add recipients retroactively.

### 6.3 `notification_events`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID shared across all recipients |
| event_key | text | Unique stable business key derived from the source action |
| topic | notification_topic | Must match the populated source FK |
| event_type | text | Allowlisted type such as `complaint.status_changed` |
| announcement_id | uuid | Nullable FK to announcements |
| complaint_id | uuid | Nullable FK to complaints |
| authorization_id | uuid | Nullable FK to visitor_authorizations |
| created_at | timestamptz | Created |

Require exactly one source. A complaint may generate many events. Use the immutable transition ID, reply ID or committed operation key in event_key so retrying the same action reuses the same event.

### 6.4 `notifications_inbox`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| event_id | uuid | FK to notification_events |
| recipient_id | uuid | FK to profiles |
| title, body | text | Minimal French inbox content safe for the intended recipient |
| read_at | timestamptz | Nullable until an explicit read action |
| created_at | timestamptz | Created |

Require `UNIQUE (event_id, recipient_id)`. Count unread rows where read_at is null. Set first-read time on the server and keep it stable on repeat requests. Resolve deep links through a fresh authorization check. Store no sensitive push payload here.

### 6.5 `notification_preferences`

| Column | Type | Rules |
| --- | --- | --- |
| profile_id | uuid | FK to profiles |
| topic | notification_topic | One preference per user and topic |
| push_enabled | boolean | Default false until opted in |
| updated_at | timestamptz | Default now, refreshed on change |

Composite PK `(profile_id, topic)`. Missing preferences disable push. Preferences never suppress the underlying inbox entry.

### 6.6 `push_subscriptions`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| profile_id | uuid | FK to profiles |
| endpoint_key | text | Unique server-generated endpoint fingerprint for deduplication |
| subscription_ciphertext | bytea | Protected endpoint and subscription material. Keys stay outside the database. |
| expires_at | timestamptz | Nullable if the provider returns no expiry |
| last_verified_at | timestamptz | Nullable until verified |
| created_at, updated_at | timestamptz | Tracked |

Require `UNIQUE (id, profile_id)` for the delivery FK. Register only after permission and authentication. Renew a subscription for the verified account. On a shared device, detach the prior subscription and its outstanding jobs before reassignment. Return only safe health information to clients.

### 6.7 `push_delivery_jobs`

| Column | Type | Rules |
| --- | --- | --- |
| id | uuid | Generated ID |
| event_id, recipient_id | uuid | Composite FK to notifications_inbox(event_id, recipient_id) |
| subscription_id | uuid | Composite FK with recipient_id to push_subscriptions(id, profile_id) |
| status | push_job_status | Default `queued` |
| attempt_count | integer | Default 0, nonnegative |
| next_attempt_at | timestamptz | Default now. Meaningful for queued work. |
| lease_until | timestamptz | Nullable. Required while processing. |
| lease_token | uuid | Nullable. Replace on every claim and require it for completion. |
| last_error_code | text | Nullable sanitized provider code |
| sent_at | timestamptz | Nullable. Set on provider acceptance. |
| created_at, updated_at | timestamptz | Tracked |

Require `UNIQUE (event_id, subscription_id)`. The subscription FK for push_delivery_jobs uses `ON DELETE CASCADE` for ephemeral delivery jobs. Keep the event and inbox independent. Save any required non-sensitive outcome before removing an endpoint. A worker may retire an ineligible job while its subscription remains active for other topics.

## 7. Entity relationship diagram

The diagram shows ownership and delivery paths. The dictionary specifies secondary actor links. Staging transfers the same upload ID into the permanent record without requiring the temporary row to survive.

```mermaid
erDiagram
    AUTH_USERS ||--o| PROFILES : identifies
    APARTMENTS ||--o{ APARTMENT_MEMBERSHIPS : has
    PROFILES ||--o{ APARTMENT_MEMBERSHIPS : occupies
    PROFILES o|--o{ AUDIT_LOGS : acts
    PROFILES ||--o{ SYSTEM_SETTINGS : updates
    APARTMENT_MEMBERSHIPS ||--o{ COMPLAINTS : originates
    COMPLAINT_CATEGORIES ||--o{ COMPLAINTS : classifies
    PROFILES ||--o{ COMPLAINT_UPLOADS : stages
    COMPLAINTS ||--o{ COMPLAINT_ATTACHMENTS : contains
    COMPLAINTS ||--o{ COMPLAINT_MESSAGES : receives
    COMPLAINTS ||--|{ COMPLAINT_STATUS_HISTORY : records
    APARTMENT_MEMBERSHIPS ||--o{ VISITOR_AUTHORIZATIONS : declares
    VISITOR_AUTHORIZATIONS ||--o{ VISITOR_EVENTS : records
    PROFILES ||--o{ ANNOUNCEMENTS : publishes
    ANNOUNCEMENTS ||--|{ ANNOUNCEMENT_RECIPIENTS : targets
    PROFILES ||--o{ ANNOUNCEMENT_RECIPIENTS : receives
    ANNOUNCEMENTS o|--o{ NOTIFICATION_EVENTS : announces
    COMPLAINTS o|--o{ NOTIFICATION_EVENTS : updates
    VISITOR_AUTHORIZATIONS o|--o{ NOTIFICATION_EVENTS : changes
    NOTIFICATION_EVENTS ||--o{ NOTIFICATIONS_INBOX : generates
    PROFILES ||--o{ NOTIFICATIONS_INBOX : reads
    PROFILES ||--o{ NOTIFICATION_PREFERENCES : configures
    PROFILES ||--o{ PUSH_SUBSCRIPTIONS : registers
    NOTIFICATIONS_INBOX ||--o{ PUSH_DELIVERY_JOBS : queues
    PUSH_SUBSCRIPTIONS ||--o{ PUSH_DELIVERY_JOBS : targets
```

## 8. Integrity constraints

### Anchor each submission to its actual membership

Use a nonpartial unique key for the referenced triple. This keeps the references valid after a membership ends. Check that the exact membership is active and belongs to the authenticated resident in the creation transaction.

```sql
ALTER TABLE public.apartment_memberships
  ADD CONSTRAINT memberships_identity_key UNIQUE (id, profile_id, apartment_id),
  ADD CONSTRAINT memberships_dates CHECK (ended_at IS NULL OR ended_at > started_at);

CREATE UNIQUE INDEX memberships_open_pair
  ON public.apartment_memberships (apartment_id, profile_id)
  WHERE ended_at IS NULL;

ALTER TABLE public.complaints
  ADD CONSTRAINT complaints_membership_fk
  FOREIGN KEY (membership_id, created_by, apartment_id)
  REFERENCES public.apartment_memberships (id, profile_id, apartment_id)
  ON DELETE RESTRICT;

ALTER TABLE public.visitor_authorizations
  ADD CONSTRAINT visits_membership_fk
  FOREIGN KEY (membership_id, created_by, apartment_id)
  REFERENCES public.apartment_memberships (id, profile_id, apartment_id)
  ON DELETE RESTRICT;
```

The partial index prevents two open records for the same pair. For backdated periods, enforce non-overlap with a GiST exclusion constraint on the pair and `tstzrange(started_at, ended_at, '[)')` using `btree_gist`, or serialize all membership writes for that pair and reject overlap. Never add uniqueness on apartment alone.

### Limit attachments and bind each event to one source

```sql
ALTER TABLE public.complaint_attachments
  ALTER COLUMN complaint_id SET NOT NULL,
  ALTER COLUMN position SET NOT NULL,
  ADD CONSTRAINT attachments_slot CHECK (position BETWEEN 1 AND 5),
  ADD CONSTRAINT attachments_unique_slot UNIQUE (complaint_id, position),
  ADD CONSTRAINT attachments_dimensions CHECK (
    width_px BETWEEN 1 AND 1920 AND height_px BETWEEN 1 AND 1920
  );

ALTER TABLE public.notification_events
  ADD CONSTRAINT events_one_source CHECK (
    num_nonnulls(announcement_id, complaint_id, authorization_id) = 1
    AND ((topic = 'announcement' AND announcement_id IS NOT NULL)
      OR (topic = 'complaint' AND complaint_id IS NOT NULL)
      OR (topic = 'visit' AND authorization_id IS NOT NULL))
  );
```

Require all non-null fields specified in the dictionary independently of these examples. Make the business keys below part of the migrations even if a server validator checks them first.

```sql
ALTER TABLE public.notifications_inbox
  ADD CONSTRAINT inbox_event_recipient UNIQUE (event_id, recipient_id);
ALTER TABLE public.push_subscriptions
  ADD CONSTRAINT subscriptions_owner UNIQUE (id, profile_id);
ALTER TABLE public.push_delivery_jobs
  ADD CONSTRAINT jobs_event_device UNIQUE (event_id, subscription_id),
  ADD CONSTRAINT jobs_inbox_fk FOREIGN KEY (event_id, recipient_id)
    REFERENCES public.notifications_inbox (event_id, recipient_id) ON DELETE RESTRICT,
  ADD CONSTRAINT jobs_device_owner_fk FOREIGN KEY (subscription_id, recipient_id)
    REFERENCES public.push_subscriptions (id, profile_id) ON DELETE CASCADE;
```

## 9. Indexing strategy

Start with primary keys, uniqueness constraints and the following query paths. Confirm selectivity and query plans on synthetic data. Add indexes on frequently joined foreign keys where existing leading columns do not cover them. Avoid indexing every field.

| Table | Candidate index or existing key | Query |
| --- | --- | --- |
| apartment_memberships | `(profile_id, apartment_id) WHERE ended_at IS NULL` | Active apartment access |
| complaints | `(created_by, created_at DESC)` | Personal history |
| complaints | `(status, priority DESC, created_at DESC) WHERE archived_at IS NULL` | Admin queue, with explicit priority ordering |
| complaint_messages | `(complaint_id, created_at, id)` | Stable thread pagination |
| complaint_status_history | Existing unique `(complaint_id, sequence_no)` | Timeline |
| complaint_uploads | `(expires_at)` and `(uploaded_by, draft_id)` | Cleanup and retries |
| visitor_authorizations | `(status, valid_from)`, `(created_by, valid_from DESC)` | Guard list and current declarations |
| visitor_events | `(occurred_at DESC)` | Administrative event monitoring |
| announcement_recipients | `(recipient_id, announcement_id)` | Addressed publications |
| notifications_inbox | `(recipient_id, created_at DESC, id)` and `(recipient_id) WHERE read_at IS NULL` | Inbox and unread counts |
| push_subscriptions | `(profile_id)` | Device fan-out and account cleanup |
| push_delivery_jobs | `(next_attempt_at, id) WHERE status = 'queued'` and `(lease_until) WHERE status = 'processing'` | Due jobs and abandoned leases |
| audit_logs | `(created_at DESC)`, `(entity_type, entity_id, created_at DESC)` | Restricted audit review |

## 10. RLS and permission matrix

These are effective permissions across UI, API, database, Realtime and Storage. A permitted action may require a narrow server operation instead of direct table access. A dash means denied. Every protected action requires an active account and valid session. Both administrative roles require verified MFA at `aal2` for privileged operations.

| Resource | Resident | Security guard | Administrator | Super administrator |
| --- | --- | --- | --- | --- |
| apartments | Linked details | Minimal destination on duty | Manage | Manage |
| profiles | Own permitted fields | Own session identity only | Manage residents only | Manage residents and staff |
| apartment_memberships | Own active assignment | — | Assign and end resident links | Same |
| audit_logs | — | — | Authorized operational subset | Restricted review |
| system_settings | — | — | — | Read and update approved keys |
| complaint_categories | Active list and historical label | — | Read | Read |
| complaints | Create and read own | — | Review, prioritize, transition, archive | Same |
| complaint_uploads | Stage and inspect own drafts | — | — | — |
| complaint_attachments | Own parent only | — | Authorized complaint access | Same |
| complaint_messages | Read own thread | — | Read and reply | Same |
| complaint_status_history | Own public timeline | — | Read | Read |
| visitor_authorizations | Declare, read current, cancel eligible own | Minimum duty view | Monitor | Monitor |
| visitor_events | — | Record permitted events through procedure | Monitor | Monitor |
| announcements | Addressed only | Addressed instructions only | Publish and manage | Same |
| announcement_recipients | — | — | Inspect authorized audiences | Same |
| notification_events | — | — | — | — |
| notifications_inbox | Own read and mark | Own read and mark | Own read and mark | Own read and mark |
| notification_preferences | Own settings | Own settings | Own settings | Own settings |
| push_subscriptions | Own device via service | Same | Same | Same |
| push_delivery_jobs | — | — | — | — |

- Derive identity from a verified session. Reject inactive accounts and revoked sessions before accepting prior access tokens. Use trusted role records. Do not trust editable claims, submitted author IDs or an apartment number.
- For resident content require ownership plus the applicable current membership. Check the parent for every child read. Ending one membership must not withdraw rights attached to a different valid membership.
- Use RLS `USING` and `WITH CHECK` as appropriate, restrict column grants and expose narrow operations. A profile owner may never update role, activation, assignments or audit fields. Restrict guard fields with a scoped projection or operation.
- Revoke direct client writes to internal events, jobs, audit rows and history. Protect worker-only data even from administrative UI sessions. Keep service credentials server-only and recheck actor authority on privileged paths that bypass RLS.
- Restrict Realtime to approved user-scoped updates. Prefer a generic refresh signal and authorized refetch for sensitive changes. Never broadcast private rows, deletion payloads, subscriptions or audit data to a shared channel.

## 11. Private Storage

| Private bucket | Server-assigned object path | Access |
| --- | --- | --- |
| `complaint-staging` | `{profile_id}/{upload_id}/original` | Scoped upload for an authorized draft owner. Processing and cleanup by trusted workers. |
| `complaint-photos` | `{upload_id}/processed.{jpg,webp}` | Worker writes. Downloads require a valid attachment and current parent access. |

Enforce `storage.objects` policies by bucket, exact registered key, ownership and stage. Deny public listing and overwriting finalized files. An unlinked processed object is invisible to residents. Use authenticated downloads for immediate revocation. Only use short-lived signed links where the remaining lifetime is acceptable. Never use `getPublicUrl()` for private assets.

Verify actual file size and type. Apply the same **15 MB per original** limit in client, API, bucket and worker. Define the byte conversion once. Bound decoded pixels and processing time. Normalize orientation, convert HEIC with server fallback, strip EXIF/GPS and re-encode. Confirm legibility and final dimensions before marking ready.

Object storage and PostgreSQL do not share a commit. Retry operations by upload ID. Remove orphaned objects through the Storage API after verifying no final attachment needs them. Cleanup must not remove attached photos when a staging row expires.

## 12. Functions and triggers

These names describe proposed migration interfaces. Keep privileged helpers in a non-exposed schema. Prefer invoker rights. For any necessary definer function, fix the search path, qualify object names, restrict its owner and revoke default execution privileges before granting specific callers access.

| Operation | Required behavior |
| --- | --- |
| `touch_updated_at` | Maintain every tracked timestamp on mutation. |
| `current_access_context` | Check verified identity, active profile, session and MFA as appropriate. Avoid circular profile-policy lookups. |
| `assign_membership`, `end_membership` | Lock relevant rows, validate dates and actor, reject overlaps and record changes. |
| `submit_complaint`, `transition_complaint`, `reply_to_complaint` | Validate role and lifecycle, preserve history and notify eligible recipients. |
| `declare_visit`, `cancel_visit`, `record_visit_event` | Validate membership, timing and allowed action. Lock the authorization for competing operations. |
| `publish_announcement`, `enqueue_notification` | Freeze eligible recipients, deduplicate events and persist the inbox and jobs. |
| `mark_notification_read` | Modify only the current recipient's first-read timestamp. |
| `claim_push_jobs`, `finish_push_job` | Worker-only lease acquisition and completion, guarded by the lease token. |
| `deactivate_profile`, `write_audit` | Enforce actor scope, block access and create a sanitized audit record. |

## 13. Transactional operations

1. **Complaint submission.** Verify authentication and lock the matching active membership. Reuse a successful request key on retry. Lock selected uploads in stable ID order. Require one owner and draft, ready state, valid expiry and distinct slots. Insert the complaint, links, first history row and associated notifications. Mark uploads attached and commit. Zero attachments is valid.
2. **Complaint update.** Lock the parent, check the expected current status and D03 permission, write the change, append the next history record and enqueue the corresponding notification atomically. Check operation_id before changing state. A duplicate request must not create a second transition.
3. **Visit.** Serialize cancellation, arrival and departure on the same authorization row. Check guard scope, current membership for entry, server time and allowed prior state after locking. Write the state and event together. Cancellation and arrival cannot both win. Record a valid departure without requiring a still-open entry window if D04 permits it.
4. **Publication.** Resolve distinct eligible profiles. Reject a publication with no recipients. Persist the announcement, audience snapshot, event, per-recipient inbox rows and eligible device jobs together. Apply the same event helper to complaint responses, status changes, visitor declarations and cancellations. On failure roll back the entire operation.
5. **Delivery.** After commit, claim due rows with a bounded batch and `FOR UPDATE SKIP LOCKED`. Set a lease and commit before network calls. Recheck eligibility, preferences and subscription ownership. Use generic French text. Retry temporary errors with bounded backoff. Recover expired leases and reject stale completions. A crash after provider acceptance can repeat a push. Inbox uniqueness remains guaranteed. Never mark a notification read from a push response.

## 14. Occupant turnover and retention

**End a membership** when someone leaves one unit. Preserve historical references, remove current access to that unit and handle outstanding declarations under D04. Continue any other valid assignment. **Deactivate the full profile** when all portal access should end.

For full deactivation, first commit the inactive flag, end open memberships, delete push subscriptions and write the audit outcome. Block new reads, writes and session renewal through application access checks. Revoke Auth sessions through a trusted server operation. Record and retry any failed external cleanup while keeping access blocked. Clean up only the current subscription on ordinary device sign-out.

Give the replacement occupant a distinct identity and membership. Never reassign old complaints, visits, files or inbox entries. Prefer archival to routine hard deletion. Apply D07 separately to staged files, final photos, complaint content, visitor records, delivery attempts, identity data, audit records and backups. Do not invent retention periods. Use authorized deletion or anonymization procedures that respect foreign keys and Storage cleanup.

## 15. Migration order

| Order | Deliverable |
| --- | --- |
| 01 | Confirm D02–D04 dependencies, available extensions and type definitions. Establish restricted helper schema and default privileges. |
| 02 | Create apartments, profiles, memberships, audit and settings. Add membership key and range protection. |
| 03 | Create complaint categories, parents, uploads, attachments, messages and history. |
| 04 | Create authorizations and events with approved visitor constraints. |
| 05 | Create announcements, recipients, events, inbox, preferences, subscriptions and jobs in dependency order. |
| 06 | Add operations, triggers, indexes, grants and tested role policies. Keep each table locked down from creation. |
| 07 | Configure private buckets, object policies, approved Realtime changes and worker permissions. |
| 08 | Apply local fixtures and run §17. Rehearse recovery with both records and private objects. |

Use versioned migrations. Defer only affected workflow values if a decision is pending. Do not reset shared databases or introduce production credentials into local tests.

## 16. Synthetic fixtures

Use a disposable local project. Seed 119 distinct fictional units and accounts covering all four roles. Include two current residents sharing an apartment, a prior resident, a replacement, an inactive profile, both administrative MFA states and two guard sessions. Add a resident with two legitimate assignments to distinguish turnover from account removal.

Include complaints with zero and five files, a rotated HEIC sample, a failed upload, a prior membership, visits before and after expiry, one resident with two devices and one with push disabled. Use mock delivery endpoints and synthetic French and Arabic names. Make the seed repeatable. Confirm the eventual 122-account allocation separately.

## 17. Database acceptance tests

Leave each item open until verified against migrations in an isolated Supabase environment. Use database tests for constraints and policies, integration tests for Auth, Storage and workers, and Playwright for user-visible results. Record evidence in PLAN.md.

- [ ] **DB01** Apply all migrations from scratch. Confirm 20 application tables, RLS enabled, no anonymous access and no unexpected grants.
- [ ] **DB02** Reject duplicate unit keys and overlapping assignments for the same pair. Permit two distinct residents in one unit and consecutive non-overlapping memberships.
- [ ] **DB03** Reject mismatched resident, apartment and membership triples on both complaints and visits. Reject ended or future memberships at creation.
- [ ] **DB04** Deny cross-resident access, including two current co-occupants, the former resident and a replacement. Cover child records, files, API and live updates.
- [ ] **DB05** Deny self-promotion, self-reactivation, administrator changes to staff roles and privileged actions without verified MFA for either administrative role.
- [ ] **DB06** Revoke a lost-device session before token expiry. Deactivate an occupant during a simulated cleanup failure and verify access remains blocked.
- [ ] **DB07** Replay a complaint with the same request key. Produce one reference and one initial history entry. Reject conflicting reuse of the key.
- [ ] **DB08** Accept five valid slots. Reject slot six, repeated slots, cross-owner uploads and oversized originals. Retry a file without duplicates.
- [ ] **DB09** Confirm HEIC orientation, metadata removal and dimension limits. Retire a failed staging object without removing a live photo.
- [ ] **DB10** Deny guard access to complaints, private photos and account management. Deny direct Storage access to unlinked processed objects.
- [ ] **DB11** Reject invalid complaint transitions. Verify history, replies, notifications and archive behavior after rollback and retry.
- [ ] **DB12** Race two arrivals and race an arrival against cancellation. Reject double exit, exit before entry and arrival after expiry. Check D04 handling for a person still inside.
- [ ] **DB13** Publish to three recipients, with one opted out and a fourth excluded. Verify three inbox rows, permitted jobs only and no duplicate rows after replay.
- [ ] **DB14** Force a failure during job creation. Verify the announcement, audience, event and inbox all roll back together.
- [ ] **DB15** Reject jobs pairing an inbox row with another user's subscription. Simulate an expired lease, stale completion, invalid endpoint and device removal. Preserve inbox history.
- [ ] **DB16** Synchronize read state across one person's devices and verify another recipient stays unread. A push acknowledgment must never change read_at.
- [ ] **DB17** Confirm immutable audit history, sanitized failure records, approved settings keys and restricted access to delivery credentials.
- [ ] **DB18** Restore a synthetic backup into isolation. Verify membership links, attachment availability and permissions after restoration.

### Implementation references

- PostgreSQL — [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html), [partial indexes](https://www.postgresql.org/docs/current/indexes-partial.html), [row locking](https://www.postgresql.org/docs/current/sql-select.html).
- Supabase — [RLS](https://supabase.com/docs/guides/database/postgres/row-level-security), [column privileges](https://supabase.com/docs/guides/database/postgres/column-level-security), [functions](https://supabase.com/docs/guides/database/functions), [MFA](https://supabase.com/docs/guides/auth/auth-mfa), [session lifecycle](https://supabase.com/docs/guides/auth/sessions).
- Supabase — [Storage access control](https://supabase.com/docs/guides/storage/security/access-control), [object deletion](https://supabase.com/docs/guides/storage/management/delete-objects), [Realtime database changes](https://supabase.com/docs/guides/realtime/postgres-changes).
