# Design

## Context

See `proposal.md` for motivation and `specs/` for observable behavior. The repository is an Expo SDK 58 starter with Expo Router routes under `src/app/`, theme/demo components, Sentry initialized in `src/app/_layout.tsx`, and no fitness persistence or test script. The current Sentry setup enables default PII and logs, so it is not suitable for real fitness data. FigCraft files and prototypes are stored under `designs/`.

## Goals / Non-Goals

**Goals:**

- Deliver the first Android-focused local fitness tracker while keeping platform-specific integrations behind boundaries for future iOS support.
- Make the FigCraft document the source of truth for screens, components, states, and interactions before implementing UI.
- Preserve a strict local-data boundary, with a user-initiated encrypted backup as the only intentional way fitness data can leave the app.
- Keep domain rules and persistence separate from route and presentation components.
- Support English, Spanish, and Portuguese with a system-default language and a manual settings preference.

**Non-Goals:**

- Implement Samsung Health, Smart Fit, or iOS health integrations in the `0.1.0` MVP.
- Add accounts, app-operated sync, analytics, cloud storage, or remote image processing.
- Estimate body composition from progress photos.
- Change the current app version while preparing this plan.

## Decisions

### UX and component source of truth

- Create and review the original mobile-first screens in the local FigCraft workspace before implementation. Use the Samsung Health screenshot for interaction ideas such as date ranges, metric selection, summaries, and trends. Use Hevy and the [FitCron barbell-row page](https://fitcron.com/exercise/remo-en-pronacion-con-barra-dorsal/) as references for exercise summary, history, demonstration media, and technique cues. Use [Yuhonas' Free Exercise DB](https://github.com/yuhonas/free-exercise-db) for built-in exercise data and its available still-image poses under the repository's Unlicense. Do not copy any reference app's visual layout, styling, branding, or page text.
- Store all FigCraft designs and prototypes under `designs/`. Include home and activity overviews, body-composition history, measurement entry with three optional photo angles, profile and unit preferences, routine library/editor, active and unplanned workouts, workout history/calendar/frequency, exercise detail with demonstration, summary, history, and instructions, privacy/backup settings, and language selection.
- Treat FigCraft layers and interactions as the UI contract. Do not add rendered components, visible states, or user-facing actions that are absent from the approved design.
- The current Impulso prototype is in review at `designs/FitBuddy-UX-Concepts-Reviewed-Image-Viewer-Components.figcraft`. It includes a same-angle measurement-photo gallery, per-record composition summary, workout calendar and activity views, resumable workout states, and the reusable components used by those flows. The gallery reuses one sample image and illustrative values; those placeholders are not implementation data.
- Measurement-photo flows must allow the user to continue without granting camera/library permission, preview or replace a draft before saving, and keep each saved image attached to its measurement and angle. Deleting a measurement deletes its attached photos.
- A saved photo opens a same-angle gallery across measurements and shows the selected record's date, weight, body-fat percentage, and muscle mass. A draft photo preview remains distinct from the saved-photo viewer.
- The workout calendar shows recorded sessions and selected-day details; a day with no recorded session is not automatically labeled as a rest day. The activity overview links to recent session history and the calendar.
- Active sessions can be paused, recovered, and minimized while navigating. A final editable report saves completed sets only; optional workout photos remain local. Replacing an exercise preserves completed sets and requires an explicit choice before changing the source routine.
- Unit preferences affect display only, not stored physical values. Manual/imported/calculated metric sources remain distinguishable, and a manual BMR value is separate from the optional Mifflin–St Jeor estimate.
- Use 7-day, 30-day, 90-day, 6-month, and 1-year ranges for body-metric charts. Provide empty states for metrics without values and do not imply populated chart examples where the prototype only shows an empty state.
- Use Atomic Design for presentation components; keep business rules, calculations, repositories, and persistence outside route files. Expo Router routes remain in `src/app/`.
- Keep code, identifiers, comments, and technical documentation in English. Keep localized user-facing copy in locale resources rather than hard-coding translations in components.

### Exercise demonstrations and detail

- Use Yuhonas' Free Exercise DB as the built-in catalog source. It contains 800+ exercises and still JPG reference poses (commonly two per exercise); it does not provide animated GIFs. Bundle selected data and images locally for offline use and present multiple poses as separate reference frames, never as continuous-motion animation.
- The current FigCraft detail screen uses schematic vector placeholders for the two poses. Replace these with the selected upstream JPGs when the catalog assets are imported.
- Localize built-in exercise names and instructions for FitBuddy's English, Spanish, and Portuguese locales. The upstream dataset is English; provide reviewed translations in locale resources rather than translating at runtime.
- Retain the upstream commit, license, and asset provenance in the repository. The Unlicense does not require user-facing attribution; an optional source credit may be shown in About/Credits. Do not hotlink exercise images or depend on the upstream website at runtime.
- Exercise detail must bring together the demonstration, exercise summary (such as muscle groups and equipment), concise technique cues, and the user's historical performance/records. Keep the screen in the original Impulso visual language rather than reproducing Hevy or FitCron's tab layout.
- Custom exercises support a user-authored brief description and may include optional user-provided local demonstration media. Missing media must not prevent the exercise from being used; show a neutral placeholder instead.
- Do not hotlink or download FitCron GIFs or copy its descriptions without permission. Do not fetch Free Exercise DB content at runtime. Track asset provenance and license, optimize bundled media for mobile storage/performance, and never require a network request to view a built-in exercise.

### Localization

- Support English (`en`), Spanish (`es`), and Portuguese (`pt`) throughout the user-facing interface.
- Use the device's system language by default when it is supported. If the system language is unsupported, fall back to English.
- Provide a settings option for the system default and each supported language. Persist a manual preference locally and apply language changes throughout the interface.
- When the user selects the system default, follow subsequent system-language changes. Format dates, numbers, and other locale-sensitive values for the active language.
- Language preference is local app state. It must not be sent to analytics or Sentry; user-entered content is not automatically translated.

### Local data architecture

- Store structured history in an on-device database and photos in app-private local file storage, referenced by measurement ID and angle. Keep a repository boundary between UI/application logic and storage.
- Store optional workout-report photos in app-private local storage referenced by session ID, and include them in user-initiated encrypted backups along with referenced progress photos.
- Keep calculations such as BMI, unit conversion, workout-frequency aggregation, and optional Mifflin–St Jeor TMB in domain logic that can be tested without rendering UI.
- Exclude data and photos from automatic Android/iOS cloud backup. Use platform-protected app storage and review SDK 58-compatible storage options before selecting packages; do not invent cryptography for local files.
- Store source, timestamp, and unit with each measurement. Imported health sources can extend this model later without changing manually recorded history.

### Sentry boundary

- Correct the starter configuration before persisting real user data: disable `sendDefaultPii` and logs, and disable performance tracing, replay, user feedback, attachments, and automatic breadcrumbs unless separately reviewed and approved.
- Use a strict allow-list for error events and sanitize exception messages/metadata before sending. Do not attach measurements, photo paths/content, profile inputs, user IDs, route parameters, requests, or input values.
- Verify with synthetic sentinel values that none appear in captured Sentry events. Technical error reports remain the only automatic outbound data.

### Encrypted backup

- Follow MacroBuddy's password-protected JSON envelope behavior: PBKDF2-HMAC-SHA-256 (600,000 iterations, fresh 16-byte salt), AES-256-GCM (fresh 12-byte nonce and 16-byte tag), and a minimum 12-character password that is never stored.
- Compress each referenced progress or workout photo once and include it in the encrypted payload. Exclude credentials, tokens, Sentry data, and unreferenced files.
- On import, authenticate and validate the complete payload, stage changes, present conflicts, then apply only after explicit confirmation. Cancellation, wrong passwords, or invalid files must leave local data unchanged.
- Select the SDK-compatible asynchronous native crypto and file APIs only after checking the Expo SDK 58 documentation and dependency support. Do not copy MacroBuddy implementation code without reviewing its compatibility and licensing; match its interoperable behavior instead.

### Health integrations and platforms

- In a later minor release, evaluate local Android Health Connect access first and verify which Samsung Health body-composition fields are actually exposed. Consider direct Samsung Health access only if its official access path is available and remains on-device.
- Smart Fit remains conditional on an official integration that does not require sending FitBuddy health data or credentials to an external service. Do not scrape private endpoints.
- Add iOS later through a platform adapter (for example, HealthKit) while preserving local storage, permission minimization, and the same UX contract.

### Version and roadmap

- Keep `package.json`, `package-lock.json`, and `app.json` at the `0.0.0` baseline while planning. `ROADMAP.md` records `0.1.0` as the first planned feature release, not as shipped.
- When a release is completed and approved, update both app-version fields and the roadmap in the same change. Keep native build numbers separate. Increment `x` only after the user's explicit instruction, `y` for functional releases, and `z` for bug-fix-only releases.

### Validation and completion

- Treat unit tests as behavioral contracts; do not weaken or rewrite them merely to make a task pass. Add or update tests only for new behavior or when existing tests are genuinely obsolete after an approved behavior change.
- Follow the repository's lint and typecheck requirements. Before declaring a UI task complete, run the app in the development environment, exercise the real flow, and compare the rendered screen with the approved FigCraft design.

## Risks / Trade-offs

- [Sensitive Sentry defaults are currently enabled] → Disable them and validate event payloads before using real data.
- [Health Connect may not expose every Samsung Health metric] → Confirm the supported record types and permissions before committing to the integration; preserve manual entry for unsupported fields.
- [Smart Fit may have no suitable local integration] → Treat it as conditional and do not compromise the privacy boundary to provide it.
- [Photo-heavy backups may become large] → Compress referenced photos, show progress/size where feasible, and set a tested size limit before implementation.
- [The source provides still poses rather than real exercise animation] → Show available poses as separate reference frames without implying continuous movement; keep any future animated-media source subject to a separately reviewed license.
- [The repository's public-domain claim covers contributed media] → Pin the source commit and retain the upstream Unlicense and provenance notes with imported assets; review any conflicting per-asset rights information before shipping.
- [Local app storage cannot protect data on a compromised or unlocked device] → Rely on platform app sandbox and device protection, document the boundary, and avoid promising protection against rooted or instrumented devices.
- [Cross-platform behavior may differ] → Ship Android first and validate iOS-specific storage/permission behavior in its own later roadmap phase.

## Migration Plan

There is no existing FitBuddy fitness data to migrate. The initial implementation can create the local schema directly. Any later schema change must preserve existing records and maintain encrypted-backup import compatibility.

## Open Questions

- Samsung Health and Smart Fit field/permission support must be verified against their current official on-device integration paths before the later integration phase is scheduled.
- Confirm whether Portuguese should be delivered as one general locale or as separate Brazilian and European Portuguese variants.
