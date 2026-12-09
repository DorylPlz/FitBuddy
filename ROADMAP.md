# FitBuddy Roadmap

This document tracks product scope, delivery status, and app versions. Update it with OpenSpec whenever a capability changes status.

## Current version

- **Configured version:** `0.0.0` in `package.json`, `package-lock.json`, and `app.json`.
- **Status:** Expo starter baseline; this is not yet a functional FitBuddy release.
- **Implemented:** Expo Router skeleton, theme, example screens, and Sentry dependency.
- **Required before storing real data:** Correct the current Sentry configuration, which enables `sendDefaultPii` and log transmission.
- **Not implemented:** Fitness data storage, measurements, photos, routines, sessions, charts, encrypted backups, health integrations, or localization.
- **Tests:** No unit-test command or infrastructure is configured yet.
- **Next target:** `0.1.0` — local, Android-first MVP. This is a planned target, not a published release or an approved configuration change.

### Initial quality baseline

Reviewed on `2026-12-08`; these findings concern the starter and do not represent FitBuddy feature failures:

- **OpenSpec:** Strict validation of the initial change passes.
- **Lint:** Reports an existing error in `src/hooks/use-color-scheme.web.ts` for synchronously updating state inside an effect.
- **Typecheck:** `npx tsc --noEmit` reports three existing starter diagnostics: missing `./animated-icon.module.css` in `src/components/animated-icon.web.tsx`, an incompatible `Pressable` ref type in `src/components/app-tabs.web.tsx`, and a missing `@/global.css` declaration in `src/constants/theme.ts`.
- **Follow-up:** Track these as baseline findings, do not weaken tests to silence them, and review errors that affect each delivery's validation.

## Status definitions

- **Planned:** Defined but not started.
- **In progress:** Implementation has started and is not complete.
- **In review:** A design deliverable is ready and awaiting user validation or approval.
- **Blocked:** Waiting on an external decision or validation.
- **Complete:** Developed and functionally reviewed in the development environment; the UI has also been compared with the approved FigCraft design.

## Release roadmap

### `0.1.0` — Local, Android-first MVP

**Overall status:** Planned  
**OpenSpec:** [`build-fitbuddy-private-fitness-tracker`](openspec/changes/build-fitbuddy-private-fitness-tracker/)

| Area | Scope | Status |
| --- | --- | --- |
| FigCraft UX | Design and review original flows for dashboard, body composition, measurement/photos, routines, active session, frequency, exercise demo/history/instructions, privacy, backups, and language settings. Use references without copying their UI. | In review: [Impulso prototype](designs/FitBuddy-UX-Concepts.figcraft), 13 screens with navigation; awaiting approval |
| Privacy | Keep measurements, profile, photos, routines, and sessions on-device; exclude them from automatic system backups; no accounts, cloud, analytics, or user-data logging. | Planned |
| Sentry | Send only sanitized errors and minimal technical metadata. Disable PII, logs, breadcrumbs, and captures/replay that could include user data; verify with synthetic data. | Planned · required before real data |
| Body composition | Manually enter weight, body fat, fat mass, muscle mass, skeletal muscle mass, body water, bone mass, visceral fat, height, BMI, and basal metabolic rate; values are optional and retain their source. | Planned |
| Calculations and units | Calculate BMI locally from weight and height. Make Mifflin–St Jeor BMR optional; request age and other formula inputs only when enabled. Support metric and imperial units. | Planned |
| Progress photos | Up to three optional photos per measurement: front, side, and back; private local storage, visual comparison, and deletion. | Planned |
| Body charts | Time-series chart for every metric, date-range selection, latest value, average, minimum/maximum, and comparisons that do not mix incompatible scales. | Planned |
| Routines | Reusable templates with no weekday schedule, a local exercise catalog, and custom exercises. | Planned |
| Exercise guides | Yuhonas Free Exercise DB still JPG poses with localized instructions and offline display; custom exercises can have a description and optional local media. Exercise details include a summary and history. | Planned |
| Sessions | Log sets, reps, load, intensity, time, rest, distance where applicable, and notes; retain session history. | Planned |
| Frequency | Charts for sessions per week and exercise frequency over selectable periods. | Planned |
| Encrypted backup | Password-protected JSON export/import with measurements, routines, sessions, and compressed photos. Validate imports and review conflicts; never modify data if canceled or failed. Exclude credentials and Sentry settings/events. | Planned |
| Localization | Support English, Spanish, and Portuguese. Follow the system language by default, allow a manual choice in app settings, and fall back to English when the system language is unsupported. | Planned; language settings represented in FigCraft |
| Release validation | Lint, typecheck, project-required tests, Android development build functional review, and comparison with FigCraft. Update versions only after explicit release approval and completion. | Planned |

**`0.1.0` exit criteria:** Complete the approved scope, review functional flows in the Android development environment, compare the UI with FigCraft, validate the privacy policy, and explicitly approve the release. Until then, `package.json`, `package-lock.json`, and `app.json` remain at `0.0.0`.

### `0.2.0` — Local health integrations

**Overall status:** Planned; subject to official technical validation.

- Evaluate Health Connect as the local Android path and confirm which body-composition metrics Samsung Health exposes.
- Request only necessary permissions and retain source/date attribution for imported data.
- Keep manual entry for unavailable fields.
- Evaluate Smart Fit only if it offers an official integration compatible with local processing and does not transmit data or credentials from FitBuddy.
- Do not use private APIs, scraping, or intermediaries that violate the privacy policy.

### `0.3.0` — iOS compatibility

**Overall status:** Planned.

- Adapt the approved screens and flows for iOS.
- Evaluate the local health integration available on iOS through a platform adapter while preserving local storage and minimal permissions.
- Maintain Android feature parity where system APIs allow it and document differences.

## Project conventions

- Keep source code, identifiers, comments, and technical documentation in English.
- Keep user-facing strings in localization resources for English, Spanish, and Portuguese; do not hard-code translated copy in UI components.
- Store FigCraft design files and prototypes under `designs/`.
- Keep business logic separate from UI and follow Atomic Design.

## Versioning rules

The app uses `x.y.z`:

- **`x`:** changes only when explicitly requested by the user.
- **`y`:** increases for a functional release.
- **`z`:** increases only for bug fixes without new functionality.

Synchronization rules:

1. `package.json`, `app.json`, and this roadmap must show the same app version.
2. A planned release target does not become the current version until that release is complete and approved.
3. Android/iOS build numbers are independent of `x.y.z`.
4. Version changes are made in the same OpenSpec change that delivers the release.
5. Unit tests guide behavior and are not weakened to make a task pass. Update them only when an approved functional change makes them obsolete. Functional review in development and comparison with FigCraft are part of acceptance.

## Roadmap change log

| Date | Change | Result |
| --- | --- | --- |
| 2026-12-08 | Initial roadmap | Recorded baseline `1.0.0`, target `1.1.0`, and future phases. The app version was not changed. |
| 2026-12-08 | Initial version correction | Updated baseline to `0.0.0`; planned MVP `0.1.0`, integrations `0.2.0`, and iOS `0.3.0`, per user clarification. |
| 2026-12-08 | Initial FigCraft concepts | Created three visual directions; the UX was awaiting selection and deeper flows. |
| 2026-12-08 | Detailed Impulso design | Developed Concept 2 as a navigable prototype; awaiting user review. No implementation was started. |
| 2026-12-08 | Localization and design organization | Added English, Spanish, and Portuguese support requirements, a system-default language setting, and the `designs/` location for design assets. |
| 2026-12-08 | Exercise detail guidance | Added offline demonstration, localized technique instructions, and per-exercise history using Hevy/FitCron as interaction references only; expanded the prototype to 13 screens. Use original or explicitly licensed assets. |
| 2026-12-08 | RepDB catalog option (superseded) | Initially selected RepDB Free, then superseded it with Yuhonas Free Exercise DB at the user's direction. |
| 2026-12-08 | Yuhonas Free Exercise DB selected | Switched the planned catalog to Yuhonas' Unlicense dataset; confirmed it supplies still JPG poses rather than animated GIFs. Updated requirements for offline pose images, localization, and license provenance. |
