# DESIGN.md — Résidence d'Alger Design System

**Applies to** the resident portal, guard interface and shared administration dashboard for 119 apartments and 122 initial accounts.

Use this file for visual decisions, [AGENTS.md](AGENTS.md) for engineering rules and [PLAN.md](PLAN.md) for implementation status. The written design rules below are ready for use. Final visual sign-off under D01 still requires review of the reference screens. Status examples illustrate presentation while D03 and D04 govern the approved workflows.

## 1. Visual philosophy and aesthetic direction

A resident should be able to report a problem in a few clear steps. A guard should be able to identify the next permitted action at a glance. An administrator should be able to scan a queue, filter it and open a record without losing their place.

- Use Midnight Navy to anchor navigation and primary actions, Warm Ivory for the canvas and White for working surfaces. Reserve Muted Gold for emphasis and Sage for positive outcomes.
- Establish hierarchy with type, alignment and spacing. Use a border only where it distinguishes a surface or separates related rows.
- Design mobile-first for residents and guards, desktop-first for administration. Preserve each workflow across intermediate widths.
- Write all visible text, accessibility labels, validation messages and notifications in French. Use English for code, identifiers and technical documentation.

## 2. Color tokens and semantic colors

Define these CSS properties once in the shared theme and map Tailwind and shadcn/ui tokens to them. Components consume semantic roles. Keep raw color values out of individual screens.

### Brand and surfaces

| CSS property | Value | Intended use |
| --- | --- | --- |
| `--color-navy-900` | `#0F1F33` | Midnight Navy. Sidebar, headings and filled primary actions |
| `--color-navy-800` | `#1A3250` | Primary hover and active navigation surface |
| `--color-ivory-100` | `#F7F5F0` | Warm Ivory application canvas |
| `--color-ivory-200` | `#EFECE4` | Table headers, secondary surfaces and row hover |
| `--color-white` | `#FFFFFF` | Forms, cards, dialogs and text on dark actions |
| `--color-gold-600` | `#A68438` | Muted Gold accent on White or Warm Ivory, focus on navy |
| `--color-gold-700` | `#78602A` | Small gold text and meaningful gold indicators on light surfaces |
| `--color-gold-100` | `#F6F0E1` | Highlighted apartment details and selected rows |

### Text, boundaries and status

| CSS property | Value | Intended use |
| --- | --- | --- |
| `--color-ink-900` | `#141B24` | Primary body text, values and labels |
| `--color-ink-600` | `#4B5563` | Secondary text, timestamps and hints |
| `--color-border` | `#DEDAD0` | Decorative dividers and card outlines only |
| `--color-border-interactive` | `#857F72` | Essential input outlines and interactive boundaries |
| `--color-sage-600` | `#4E6E58` | Sage success text and positive actions |
| `--color-sage-100` | `#EBF1ED` | Positive status background |
| `--color-warning-700` | `#9A5B13` | In-progress and pending status text |
| `--color-warning-100` | `#FEF7EC` | Pending status background |
| `--color-danger-700` | `#9B2C2C` | Errors, urgent alerts and destructive actions |
| `--color-danger-100` | `#FDF2F2` | Error and urgent alert background |
| `--color-focus-light` | `var(--color-gold-700)` | Focus against light surfaces |
| `--color-focus-dark` | `var(--color-gold-600)` | Focus against navy surfaces |

### Verified pairings

Ratios below assume opaque solid colors. Compare unrounded values with the threshold. Recheck combinations whenever the theme, opacity or surrounding surface changes.

| Foreground | Background | Contrast |
| --- | --- | ---: |
| White | Midnight Navy | 16.61:1 |
| Primary ink | Warm Ivory | 15.90:1 |
| Secondary ink | Warm Ivory | 6.94:1 |
| Dark gold | Subtle Ivory | 5.08:1 |
| Sage | Sage tint | 4.96:1 |
| Warning | Warning tint | 5.09:1 |
| Danger | Danger tint | 6.87:1 |
| Interactive border | White | 3.98:1 |
| Muted Gold | Navy active | 3.70:1 |

Muted Gold on White measures **3.51:1** and on Subtle Ivory **2.98:1**. Use dark gold for ordinary gold text on light backgrounds and for essential gold indicators on Subtle Ivory. The decorative border measures **1.40:1** on White. It cannot be the only way to recognize a field. On the navy sidebar, mark the active destination with a gold indicator, white label and `aria-current="page"`.

## 3. Typography and localization

Use **Plus Jakarta Sans** for the interface, **JetBrains Mono** for technical references and **Noto Sans Arabic** as the Arabic fallback. Load the needed fonts through `next/font`. Prefer tabular numerals for times, dates, references and counts. Keep names and ordinary labels in the primary face.

| Style | Mobile size / line height | Desktop size / line height | Weight |
| --- | --- | --- | ---: |
| Page title | 22 / 28 | 26 / 32 | 600 |
| Section title | 17 / 24 | 18 / 26 | 600 |
| Card title | 16 / 22 | 16 / 22 | 600 |
| Body | 15 / 22 | 14 / 20 | 400 |
| Input | 16 / 24 | 14 / 20 | 400 |
| Button | 15 / 22 | 14 / 20 | 600 |
| Form label | 14 / 20 | 13 / 18 | 500 |
| Caption | 12 / 16 | 12 / 16 | 400 |

Values are CSS px equivalents at default zoom. Implement scalable text in `rem` with flexible line heights. Reserve captions for secondary metadata.

- Set the document language to `fr`. Use French formatting and the `Africa/Algiers` time zone. Examples include *21 déc. 2026 à 14 h 30*, *Bât. B · Apt 42* and `REC-2026-014`.
- Preserve diacritics, apostrophes, spaces and Arabic characters. Use `dir="auto"` for user-entered names and descriptions and isolate mixed-direction values with `<bdi>` when embedded in a sentence.
- Allow labels and buttons to wrap. Keep critical names, statuses, times, errors and confirmation details fully available. Use a concise label before reducing its font size.

## 4. Spacing, borders and elevation

| Element | Rule |
| --- | --- |
| Spacing scale | 4, 8, 12, 16, 20, 24 and 32 px. Use 4 px for tightly related details. |
| Page gutters | 12 px compact, 16 px mobile, 24 px tablet, 32 px desktop |
| Card | White, 1 px structural border, 8 px radius, 16 px mobile or 20–24 px desktop padding |
| Controls | 6 px radius, 1 px boundary where required |
| Status pill | 9999 px radius, 8 px horizontal and 4 px vertical padding |
| Floating surface | Only dialogs and toasts may use `0 4px 16px rgba(15, 31, 51, 0.08)` |

Use lists and dividers for related items. Keep headings aligned with the content they describe. Keep one clear reading order when a layout collapses.

## 5. Responsive breakpoints

| Width in CSS px | Layout behavior |
| --- | --- |
| 320–359 | Compact single column. Stack primary shortcuts and allow navigation labels to wrap. |
| 360–479 | Standard mobile layout. Keep actions within thumb reach. |
| 480–767 | Wider single column. Constrain forms and use available space for previews. |
| 768–1023 | Adaptive tablet layout. Allow a guard list and selected record side by side if both fit. |
| 1024–1279 | Collapsible administrative sidebar. Reflow filters and metric blocks. |
| 1280–1439 | Standard desktop layout. Support 1366 × 768 without hiding table actions. |
| 1440 and above | Full dashboard with 240 px sidebar. Cap the main content at 1440 px excluding the sidebar. |

Treat these widths as layout thresholds. Reflow earlier if enlarged text needs more room. Avoid page-level horizontal scrolling. Preserve the last control beneath fixed UI using its actual height plus the safe-area inset.

## 6. Role-specific layouts

### Resident portal

- Keep the header compact. Show the apartment badge and an accessible notification bell with an unread count. Place update notices below the header when needed.
- Lead with a short greeting and **Signaler une anomalie** and **Déclarer un visiteur**. Give the first action visual priority and use an outline for the second. Stack them when French labels need the space.
- Follow with **Annonces récentes**, **Réclamations actives** and **Visiteurs attendus**. Use short lists and specific links such as *Toutes les annonces*. Keep urgent announcements prominent.
- Limit the bottom bar to **Accueil**, **Réclamations**, **Visiteurs** and **Profil**. Allow flexible height at larger text sizes. Include `env(safe-area-inset-bottom)` in the bar and reserve matching space in the content.

### Security guard

Place a visible search label, *Nom du visiteur ou n° d’appartement*, beside or above the field. Show the last successful verification time and current availability. Keep name, destination, authorized time and state together on a flat record.

**Show only the next permitted action.** Resolve actions from the current server state. The following examples depend on D04.

| Displayed state | Action |
| --- | --- |
| Attendu, within the valid window | **Enregistrer l’entrée** in Navy or Sage |
| Entré | **Enregistrer la sortie** as an outlined action |
| Annulé, expired before arrival, or Sorti | No entry action. State the reason in French. |
| Verification unavailable | **Vérification indisponible** with **Réessayer**. Disable arrival and departure. |

While saving, prevent duplicate taps. Show the resulting state only after confirmation. Preserve the departure path for a visitor already inside according to the approved expiry policy. Keep opposing actions at least 16 px apart wherever both legitimately appear.

### Administration and super administration

Use one dashboard with role-appropriate navigation. Keep staff management and privileged configuration exclusive to the super administrator. Enforce authorization independently of visibility.

- Use a Midnight Navy sidebar and a Warm Ivory workspace. Collapse the sidebar into a labeled menu at narrow widths. Restore focus to the trigger when closed.
- Start with four compact metrics — **Réclamations à traiter**, **Réclamations en cours**, **Visiteurs attendus** and **Visiteurs présents**. Each opens its corresponding filtered list. Clarify the time range where needed.
- Reflow four columns to two and then one as space requires. Put the working table or queue directly below. Preserve filters, page and scroll position after inspecting a record.

## 7. Component specifications

Reuse shared shadcn/ui primitives. Add variants to one shared component before creating a new visual pattern.

### Buttons and controls

| Property | Specification |
| --- | --- |
| Minimum button height | 48 px mobile, 44 px desktop |
| Padding and gap | 16 px horizontal, 8 px between icon and label |
| Button icon | 18–20 px with a 44 × 44 CSS px minimum interaction area |
| Primary | White on Navy, Navy Active on hover. One dominant action per group. |
| Secondary | Navy text with a visible outline on a light surface |
| Ghost | Low-priority contextual action with a clear focus state |
| Destructive | White on Danger. Name the consequence, such as **Annuler la visite**. |
| Success | White on Sage for a positive operational action |
| Icon-only | Familiar symbol, specific French accessible name and visible focus |

Support rest, hover, focus, pressed, busy and disabled states. A checkbox glyph can be small if its label and hit area together provide at least 44 × 44 CSS px. During submission, retain the button width and use a short busy label such as *Envoi en cours…*.

### Status, dialogs and sheets

| Meaning | Example labels | Treatment |
| --- | --- | --- |
| New or waiting | Soumise, En attente | Ink on Subtle Ivory |
| In progress | Prise en charge, En cours de traitement, Attendu | Warning on Warning tint |
| Positive | Résolue, Entré, Autorisé | Sage on Sage tint |
| Finished | Clôturée, Sorti | Secondary ink on Subtle Ivory |
| Cancelled or expired | Annulée, Expirée | Danger on Danger tint |
| Urgent | Urgence | Danger banner with explicit action or instructions |

Always include the French label. Match grammatical gender to the displayed noun. A status pill describes a record and should not resemble a button. For a destructive dialog, identify the affected record, explain the consequence, focus the safe action first and return focus on close.

## 8. Forms, validation and photos

- Use a visible, associated label above every input. Group related fields with a legend. Mark required fields consistently and describe formats only where needed.
- Use minimum heights of 48 px on mobile and 44 px on desktop, 12 px horizontal padding, 8 px label spacing, 16 px between fields and 4 px before errors. Start multiline fields at 120 px and allow them to grow.
- Support default, hover, focus, filled, disabled, read-only and invalid states. Associate errors using `aria-describedby` and set `aria-invalid` where appropriate. Preserve valid entries. Move focus to the first invalid field after submission.
- Scroll the focused input into view as the available viewport changes. Keep the final field and submit action reachable with the software keyboard open. A fixed bottom spacer alone is insufficient.
- Use up to **5 photos** and **15 MB per original**. Show square or 4:3 previews with 8 px corners. Give every photo a progress indicator, an accessible remove control and an inline retry action when needed. Wrap the grid so controls never overlap. Preserve the description and successful files during retry.
- Use specific messages such as *La photo dépasse 15 Mo. Choisissez une photo plus légère.* Label repeated controls distinctly, for example *Retirer la photo 2*.

## 9. Data tables

| Property | Standard |
| --- | --- |
| Header | 44 px minimum, Subtle Ivory, sticky where helpful |
| Data rows | 52–56 px minimum, White, Warm Ivory on hover |
| Cells | 12–16 px horizontal padding. Align text left and numbers right. |
| Selected row | Gold tint plus a visible selection marker |
| Pagination | 20 rows by default with 10, 20 and 50 available |

Use semantic headings and accessible sort controls. Identify the current sort direction. Provide search, filter, clear and pagination controls where useful. Distinguish an empty collection from zero search results. Offer **Effacer les filtres** for the latter.

On narrow screens, prioritize identifier, status and next action. Move secondary fields into accessible record details. If two-dimensional comparison is essential, constrain scrolling to a labeled, keyboard-accessible table region. Never hide a required action.

## 10. Iconography

Use **Lucide React** outline icons with a default stroke width of 1.75. Use 16 px for metadata, 20 px for actions and 24 px for navigation. Pair navigation icons with visible French labels. Hide decorative icons from assistive technology. Avoid mixing icon libraries and using emoji as controls.

## 11. Motion and interactions

| Interaction | Duration |
| --- | ---: |
| Button feedback | 100 ms |
| Hover or dropdown | 150 ms |
| Dialog, navigation or toast | 200 ms |
| Bottom sheet | 250 ms |

Use opacity and small transforms to clarify changes. Respect `prefers-reduced-motion` by removing nonessential transitions and skeleton animation. Never delay a guard action or obscure a validation error for animation.

## 12. Loading, empty, error and success states

Use each state where it applies. Preserve page context and avoid duplicate notifications.

| State | Behavior | Example |
| --- | --- | --- |
| Loading | Match the dimensions of the incoming list or table. Mark the busy region. | *Chargement des visites…* |
| Empty | Give a brief explanation and one useful next action, if available. | *Aucune réclamation en cours.* · **Créer une réclamation** |
| Error | Keep input intact. Explain the failure close to its source. Offer retry only when useful. | *L’envoi a échoué.* · **Réessayer** |
| Success | Confirm the saved result and update the affected record. | *Réclamation envoyée.* |
| PWA update | Show a persistent, non-blocking banner. Protect unfinished work in all tabs. | *Nouvelle version disponible.* · **Mettre à jour** / **Plus tard** |

Keep urgent instructions in a persistent view. A disappearing toast cannot be the only record of an error or emergency. Lock-screen push messages must remain generic, for example *Vous avez une nouvelle notification.*

## 13. Accessibility

Use [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/) as the accessibility target. The project adopts a 44 × 44 CSS px minimum target for standalone controls.

- Maintain **4.5:1** for normal text and **3:1** for large text. Essential control boundaries, state indicators and focus cues need **3:1** against adjacent colors. Check each foreground and background pairing.
- Provide a continuous **2 px solid focus outline with 2 px offset**. Choose the light or dark focus token based on the adjacent surface. Use a contrasting double outline where the surrounding surface varies. Keep focus visible above sticky UI.
- Support keyboard-only operation, logical tab order, a skip link, semantic landmarks, one main page heading and descriptive accessible names. Contain focus in modal dialogs and allow safe dismissal.
- Announce important changes with an appropriate live region. Use polite announcements for routine updates and reserve alerts for time-sensitive failures. Do not move focus on every background refresh.
- Check reflow at **320 CSS px** and text resizing at **200%** independently. Also stress-test their combination. Allow wrapping and vertical growth. Preserve full functionality, including fixed navigation, validation and final actions.

## 14. Visual restrictions

No decorative gradients, glowing shadows, glassmorphism, emoji icons, oversized marketing headers, generic hero grids or looping decorative motion. Avoid nested cards, excessive corner rounding, competing bold weights and duplicate explanations. A chart or metric must support an operational decision.

Use fictional Algerian data in fixtures, demonstrations and screenshots. Never use real resident details, private photos, visitor identities or credentials. Do not add payment, financial or unapproved feature screens. Reuse the shared theme across roles and preserve approved design decisions between tasks.

## 15. Visual verification protocol

For every significant interface change, follow the applicable verification level in [AGENTS.md](AGENTS.md). A passing build alone cannot establish visual quality.

| Viewport | Primary inspection |
| --- | --- |
| 320 × 568 | Wrapping, navigation, guard actions and final form controls |
| 390 × 844 | Resident home, complaint creation and visitor declaration |
| 430 × 932 | Wide mobile spacing, photo grid and bottom sheets |
| 768 × 1024 | Guard view, search, record selection and orientation changes |
| 1366 × 768 | Laptop sidebar, filters, working table and pagination |
| 1440 × 900 | Administration overview, queue density and detail panels |

### Review sequence

- [ ] Launch the affected routes with deterministic synthetic data. Capture Playwright screenshots for relevant roles and widths, including one populated and one applicable alternate state.
- [ ] Compare the result with this file and any approved reference. Check type hierarchy, spacing, color roles, alignment, wrapping, focus and unintended overflow.
- [ ] Exercise long French and Arabic values, five photo previews, an inline error, keyboard-only navigation, 200% text resizing and reduced motion.
- [ ] Confirm the guard sees only the permitted transition, including unavailable verification. Confirm administration filters survive opening and closing a record.
- [ ] Inspect physical-device behavior separately for the keyboard, camera, safe areas and installed PWA. Distinguish these results from viewport emulation.
- [ ] Correct defects and recapture affected screens. Record evidence and unresolved checks in the verification log in [PLAN.md](PLAN.md). Keep unverified work open.

### Visual references

Reserve `design/references/` for approved screenshots. Suggested filenames are `login.png`, `resident-home.png`, `resident-complaints.png`, `resident-new-complaint.png`, `resident-visitors.png`, `guard-dashboard.png`, `admin-dashboard.png` and `admin-complaints.png`.

These names describe the intended reference set. Do not treat a newly captured test screenshot as an approved baseline or overwrite an approved image during a test run. Until the reference screens have been reviewed, record D01 visual sign-off as pending.
