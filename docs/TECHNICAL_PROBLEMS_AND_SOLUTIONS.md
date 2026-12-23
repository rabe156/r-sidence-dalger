# Résidence d’Alger — Technical problems and solutions

This guide covers six implementation risks for the resident portal serving 119 apartments and 122 planned accounts. It uses the architecture in `TECHNICAL_CHOICES.md` and the four roles in `FUNCTIONAL_REQUIREMENTS.md`. The checklists describe tests to run before release.

| Problem | Required outcome |
| --- | --- |
| 1. Missing or duplicate notifications | Each intended recipient has one durable inbox entry per event. |
| 2. Session expiry and account recovery | Users retain valid sessions and can recover access or revoke a lost session. |
| 3. Complaint photo processing | Residents can submit readable photos and retry individual failures. |
| 4. Stale releases and damaged caches | Updates preserve work in progress and recover from missing assets. |
| 5. Unauthorized access | Every data and file request respects the user’s current permissions. |
| 6. Mobile interface and accessibility | Residents and staff can complete forms without hidden controls or lost input. |

## 1. Missing or duplicate notifications

**Problem.** A push alert may fail, a subscription may expire, or a background job may run twice. A resident could miss an announcement or see the same update repeatedly.

### Centralized notification system

```text
                     Administration
                           |
                  Publish announcement
                           |
             Save in one PostgreSQL transaction
                           |
             +-------------+-------------+
             |                           |
       In-app inbox                Push delivery jobs
       One row per recipient             |
             |                      Web Push worker
       History and read state            |
                                    Subscribed devices
```

**Store every notification in the database regardless of push delivery.** Use the inbox as the authoritative history for announcements, complaint updates and visitor alerts.

1. Save the event, its intended recipients and queued delivery jobs in one transaction. Start push delivery only after the transaction commits.
2. Give each event a stable ID. Enforce a unique pair of `event_id` and `recipient_id` in the inbox so retries cannot create a second entry.
3. Store `read_at` per recipient. Display an unread count, a chronological history and a mark-as-read action. Only a user action changes read status. Push acceptance does not prove that someone read the message.
4. Keep a separate subscription per device. Recheck it when the user opens notification settings or signs in. Renew it when permission allows, remove expired endpoints and detach subscriptions on sign-out or account deactivation.
5. Track delivery attempts separately from inbox records. Retry temporary failures with increasing delays and a retry limit. Use a generic lock-screen message and check authorization before displaying sensitive details.
6. Provide a **Notification settings** page with permission status, preferences and a **Send test notification** button. Report whether the request was accepted and let the user confirm receipt.
7. For urgent announcements, give administrators a secondary communication procedure, such as an SMS or a phone call. Record who initiated it and when. The channel remains to be selected.

### Acceptance tests

- [ ] Publish to three accounts, including one with push disabled. All three receive one inbox entry. A fourth account outside the audience receives none.
- [ ] Repeat the publication job and expire one subscription. History stays intact, no inbox duplicates appear and the expired endpoint is retired.
- [ ] Read a message on one device. The same account’s unread count updates elsewhere without affecting another recipient.

## 2. Session expiry and account recovery

**Problem.** Unexpected sign-outs interrupt work. A forgotten password or a lost device can leave a resident locked out or an old session active.

### Persistent authentication and recovery

- Use Supabase Auth with the Next.js session integration. Persist sessions securely, renew them automatically and validate the authenticated identity on the server. Keep tokens out of logs and URLs used for application navigation.
- Coordinate renewal across open screens. If renewal fails, stop protected actions, retain unsent form data in memory where safe and prompt for sign-in. Restore the draft only for the same verified account.
- Put **Forgot password** on the sign-in page. Use a single-use, time-limited recovery link, rate-limit requests and return the same message whether the account exists or not.
- Provide administrator-assisted recovery after identity verification. An authorized administrator triggers a reset and records the action. Staff must never view or choose the resident’s password.
- Provide a way to revoke lost-device sessions. If the affected session cannot be identified, revoke all sessions and require fresh sign-in. Remove associated push subscriptions.
- For actions requiring immediate revocation, check the active session and account status on the server and in the relevant data-access policies. An already issued access token can remain valid until it expires.

### Acceptance tests

- [ ] Reopen the portal with a valid session and renew an expiring session while editing a complaint. Neither action loses the draft.
- [ ] Complete a password reset, then verify that the used link and an expired link are rejected.
- [ ] Revoke a lost session. Confirm that protected actions fail immediately for that session, including before its previous access token expires.

## 3. Complaint photo processing and upload failures

**Problem.** Large files, unsupported encodings, incorrect orientation and duplicate retries can leave a complaint with missing, unreadable or repeated photos.

### Proposed initial configuration

| Parameter | Proposed value |
| --- | --- |
| Maximum photos per complaint | 5 |
| Maximum original file size | 15 MB per image |
| Target compressed size | 300–800 KB per image |
| Maximum image dimension | 1920 px on the longest side |
| Storage format | JPEG or WebP |
| Upload progress indicator | Yes, per photo |
| Failed upload retry | Yes, per photo |
| HEIC conversion | Yes, with server fallback |

### Processing sequence

1. Check count and original file size before upload. Repeat the checks on the server, including a final count check when linking files to the complaint.
2. Upload to a private staging area using a unique attachment ID. Enforce access policies, validate actual file contents and bound decoded pixel count and processing time.
3. Apply orientation before stripping metadata, including GPS coordinates. Convert HEIC on the server if local conversion fails. Resize proportionally without enlarging small images, then encode as JPEG or WebP.
4. Treat 300–800 KB as a compression target. Preserve the legibility of damage, cracks and labels. A clear image below 300 KB needs no enlargement.
5. Show a preview, progress and a retry action for each file. Reuse the attachment ID on retry. Keep successful files and complaint text intact.
6. Link validated files to the complaint in PostgreSQL and store the images in private Supabase Storage. Clean up abandoned staging objects. If an image fails, let the resident retry or explicitly remove it before submitting.

### Acceptance tests

- [ ] Accept five valid files. Reject a sixth file and a file larger than 15 MB with a clear explanation.
- [ ] Process a rotated HEIC image through the fallback. Verify orientation, dimensions, readable detail and removal of GPS metadata.
- [ ] Fail the third of five uploads and retry it twice. The complaint retains its text and ends with exactly five distinct attachments.

## 4. Stale releases and damaged caches

**Problem.** A new release can leave an open screen using old code alongside new assets. An automatic reload can erase an unfinished complaint or interrupt a guard recording a visitor’s arrival.

### Controlled updates and recovery

1. **Version each release.** Assign a build ID, use content hashes for static files and give each application cache a versioned name. Keep the previous release’s assets available while old screens are still in use.
2. **Detect updates automatically.** Check the service worker registration on launch and when the portal returns to the foreground. Display an update notice when a new worker is ready.
3. **Protect unfinished work.** Offer **Update now** and **Later**. Check for pending edits and uploads across open tabs. Defer activation until work has been saved or the user explicitly agrees to discard it.
4. **Activate safely.** Coordinate activation across tabs, then reload each screen once when the new worker takes control. Maintain API compatibility during the transition.
5. **Invalidate selectively.** Cache only approved static assets. Exclude authenticated responses, complaint photos, visitor records and account pages. Remove obsolete application caches once no active screen depends on them.
6. **Recover from corruption.** On a missing or invalid asset, bypass the affected cache and fetch a fresh copy. Allow one automatic recovery attempt. If it fails, show a repair action and the build ID for support. Preserve drafts and avoid reload loops.

### Acceptance tests

- [ ] Deploy a new build with a complaint open in one tab and an upload in another. The update waits, and both tasks finish without losing data.
- [ ] Remove a cached script and reopen the portal. Recovery restores the screen or shows a usable repair option without repeatedly reloading.
- [ ] Inspect the service worker cache after sign-out. No complaint, personal profile or visitor data remains there.

## 5. Unauthorized access to accounts, records and photos

**Problem.** A resident could access another apartment’s records, a guard could see unrelated complaints, or a former occupant could retain access following a move.

### Authorization rules

| Role | Permitted access | Boundary to enforce |
| --- | --- | --- |
| Resident | Own complaints, attachments, visitor declarations, assigned apartment details and addressed announcements | No access to another resident’s private records or role settings |
| Security guard | Visitor information required to verify authorizations and register arrivals and departures | No access to complaints, private photos or account management |
| Administrator | Resident accounts, apartments, complaints, visits and communications | No elevation of privileges or management of administrator access |
| Super administrator | Administration functions, administrator access and system configuration | Privileged actions require two-factor authentication and auditing |

### Enforcement

- Disable public self-registration in Supabase Auth. Route account creation through an authorized server action. Administrators can provision residents. Reserve staff privilege assignments for the super administrator.
- Validate the signed-in user, current role, active status and relationship to the requested record on every server action. Ignore role or owner values supplied by the client when deciding permissions.
- Enable PostgreSQL Row Level Security (RLS) on exposed tables. Define explicit policies for reading, creating, changing and deleting records. Prevent users from changing their own roles or apartment assignments.
- Keep complaint photos in private buckets. Apply storage policies tied to the parent complaint. Prefer authenticated downloads for sensitive material. Keep privileged Supabase keys exclusively on the server.
- Require two-factor authentication for administrators and super administrators. Enforce the verified second factor at the server and data-access layers before privileged operations.
- When a resident leaves, deactivate the account, end the apartment association, revoke sessions and remove push subscriptions. Give the next occupant a separate account. Preserve earlier records according to the approved retention policy.
- Log account creation, deactivation, recovery, role changes and privileged actions with actor, target, timestamp and outcome. Restrict log access and exclude credentials, tokens and private image contents.

### Acceptance tests

- [ ] Using two test residents, verify that each can access only their own private records and photos through the UI, API and storage layer.
- [ ] Verify that a guard can record a permitted arrival but cannot open a complaint photo or change an account.
- [ ] Verify that an administrator without a completed second factor cannot perform privileged actions. Confirm that an administrator cannot grant themselves super administrator access.
- [ ] Replace a test occupant. The former account loses access immediately, and the new account cannot read the former occupant’s complaints or visitor declarations.

## 6. Mobile interface and accessibility

**Problem.** Fixed navigation can hide form controls. Small touch targets can lead to accidental actions, and long labels or enlarged text can make a form difficult to complete.

### Mobile-first interface

- **Responsive layouts.** Use flexible grids and components that wrap naturally. Stack form fields on narrow screens. Keep essential actions visible when a table changes into a list.
- **Touch targets.** Aim for at least 44 × 44 CSS pixels for primary controls. Separate actions with opposite effects, such as recording an arrival and cancelling an authorization.
- **Safe areas.** Account for the top and bottom safe-area insets, especially around fixed headers, navigation and action bars. Reserve enough space beneath the last field.
- **Accessible typography.** Use scalable text, visible labels, clear contrast and text descriptions for errors and statuses. Allow zoom and provide visible keyboard focus.
- **Keyboard-aware forms.** Keep the focused field, validation message and submit action reachable while the on-screen keyboard is open. Preserve entered data after validation errors.
- **Physical testing.** Complete the actual complaint, visitor and administration workflows on physical devices. Include long names, large text and a form containing five photo previews.

### Acceptance tests

- [ ] At a width of 320 CSS pixels and separately at 200% text zoom, verify that essential fields and actions remain readable and reachable.
- [ ] With the keyboard open, edit the last field of a visitor form, correct a validation error and submit it without losing previous entries.
- [ ] On a physical device, submit a complaint with five photos and record an arrival and departure. Confirm that fixed controls obscure no content and each action produces one result.

---

## Implementation references

- [Supabase sessions and revocation](https://supabase.com/docs/guides/auth/sessions) · [Multi-factor authentication](https://supabase.com/docs/guides/auth/auth-mfa)
- [PostgreSQL Row Level Security in Supabase](https://supabase.com/docs/guides/database/postgres/row-level-security) · [Private storage buckets](https://supabase.com/docs/guides/storage/buckets/fundamentals)
- [OWASP file upload guidance](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) · [Password recovery guidance](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [Service worker lifecycle](https://web.dev/articles/service-worker-lifecycle) · [Push subscription lookup](https://developer.mozilla.org/en-US/docs/Web/API/PushManager/getSubscription)
- [W3C guidance on touch target size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
