# Résidence d’Alger — Technical choices

This document records the proposed implementation for the resident portal described in `FUNCTIONAL_REQUIREMENTS.md`. The project scope is confirmed. The stack below is the recommended starting point for development.

## 1. Project scope

The portal serves **119 apartments** with **122 accounts** expected at launch. The number of accounts per role remains open. Keep apartments and user accounts as separate records so a change of occupant does not require changing the apartment record.

The application has exactly four roles.

| Role | Primary interface | Main responsibilities |
| --- | --- | --- |
| Resident | Mobile dashboard | Submit complaints with photos, track responses, declare visitors and read announcements |
| Security guard | Mobile or tablet visitor list | Verify active authorizations and record arrivals and departures |
| Administrator | Desktop dashboard | Manage residents, apartments, complaints, visitor declarations and communications |
| Super administrator | Administration dashboard with additional controls | Manage administrator access and system configuration |

Payments, monthly charge tracking, payment reminders, receipts, financial reporting and finance dashboards are out of scope. The system has no finance or maintenance employee role.

## 2. Application architecture

Build one **Progressive Web Application (PWA)** using a **modular monolith**. Residents and guards use mobile-first screens. Administrators use a responsive dashboard optimized for larger screens. All four roles share one application and one backend.

Distribute the portal through an HTTPS link or QR code. Residents can use it in a browser or install it on their home screen. This approach avoids separate Android and iOS releases and allows management to use the same portal on a computer.

Keep account management, complaints, visits, announcements and notifications in separate modules within one Next.js project. For the planned scale, this keeps deployment and testing straightforward. Database workload will depend on queries, concurrent activity and upload volume. The account count alone does not predict peak demand.

## 3. Recommended technology stack

| Layer | Choice | Purpose |
| --- | --- | --- |
| Application | Next.js with React | Build the dashboards, shared components and server-side actions |
| Language | TypeScript | Share data types across the interface and server code |
| Styling | Tailwind CSS | Keep layouts and controls consistent across phones and desktops |
| PWA | Web App Manifest and service worker | Define the icon and standalone display, handle push events and cache selected assets |
| Backend | Supabase | Provide managed database, authentication and file services |
| Database | PostgreSQL | Store structured records and relationships |
| Authentication | Supabase Auth | Manage sign-in, sessions and password recovery |
| Authorization | PostgreSQL Row Level Security and server-side checks | Limit access according to role and record ownership |
| File storage | Supabase Storage | Keep complaint photos in private storage and link them to database records |
| Live updates | Supabase Realtime | Refresh open screens when relevant records change |
| Device notifications | Web Push API | Notify subscribed devices about announcements and complaint updates |
| Version control | GitHub | Track source code, database migrations and project documentation |

## 4. How the components work together

```text
Residents and guards                 Administrators
     Phone or tablet                Desktop or mobile
            |                               |
            +---------------+---------------+
                            |
                 Next.js application
              React UI and server logic
                            |
          +-----------------+------------------+
          |                 |                  |
    Supabase Auth      PostgreSQL       Supabase Storage
      Sessions       Portal records      Private photos
                            |
                   Changes and events
                            |
                 +----------+----------+
                 |                     |
           Realtime updates      Web Push via server
            Open screens         Subscribed devices
```

### Example workflow for a complaint

1. A resident signs in, describes a problem and attaches a photo.
2. The application checks the resident’s permissions, saves the photo privately and links it to the complaint in PostgreSQL.
3. The administrator sees the new complaint and updates its status.
4. The resident can read the response in the portal. Realtime refreshes an open screen, while Web Push alerts a subscribed device.
5. If notifications are disabled, the response remains available in the complaint history.

## 5. Recommended implementation rules

### Access and privacy

- Enforce permissions on the server and in database and storage policies. A hidden menu item alone provides no access control.
- Restrict residents to their own complaints, visitor declarations and authorized apartment information. Limit guards to the information needed for visitor checks.
- Keep privileged credentials on the server. Avoid personal details in lock-screen notifications.
- Store file references in PostgreSQL. Compress uploaded photos and measure actual storage use before choosing long-term capacity.

### Connectivity and notifications

- Cache static interface assets for limited offline use. Keep private records out of the default offline cache.
- Verify visitor authorizations against the current server record. When offline, show that verification is unavailable. A cached visitor list cannot confirm authorization.
- Show a successful submission only after the server confirms it. Preserve the form on a connection failure so the user can retry.
- Ask residents to enable notifications voluntarily. Include home-screen installation guidance for iPhone users and keep announcements accessible in the portal.

## 6. Decisions still open

| Decision | What remains to be agreed |
| --- | --- |
| Account setup | How to distribute the 122 accounts, invite residents and handle changes of occupancy |
| Deployment | Hosting provider, domain, service plan and hosting region |
| Data management | Photo size limits, retention periods, backups and recovery procedures |
| Optional features | Document management, visitor history, security incident reporting and maintenance scheduling |

The earlier workload and storage figures were illustrative estimates. Validate them with usage data during a pilot before committing to a hosting plan.
