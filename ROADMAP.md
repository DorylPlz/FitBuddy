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
| FigCraft UX | Design and review original flows for home, progress, measurement/photos, profile and preferences, routines, workouts, activity/calendar, exercise guides, privacy, backups, and language settings. Treat the approved screens, states, interactions, and reusable components as the UI contract. | In review: [Impulso prototype](designs/FitBuddy-UX-Concepts-Reviewed-Image-Viewer-Components.figcraft); no UI implementation has started. Gallery examples use one sample photo and illustrative values. Exercise-guide poses are schematic placeholders pending selection of the bundled catalog images. |
| Privacy | Keep measurements, profile, photos, routines, and sessions on-device; exclude them from automatic system backups; no accounts, cloud, analytics, or user-data logging. Let users delete individual records and all local data, with clear confirmation and deletion of attached photos. | Planned |
| Sentry | Send only sanitized errors and minimal technical metadata. Disable PII, logs, breadcrumbs, and captures/replay that could include user data; verify with synthetic data. | Planned · required before real data |
| Body composition | Save dated partial measurements for weight, body fat, fat mass, muscle mass, skeletal muscle mass, body water, bone mass, visceral fat, height, BMI, and basal metabolic rate. Keep empty fields empty and identify each value as manual, imported, or calculated. | Planned |
| Calculations and units | Calculate BMI locally from weight and height. Keep manual/imported BMI and BMR distinct from calculated values. Make Mifflin–St Jeor BMR optional; do not request its profile inputs while disabled. Let users choose metric or imperial display units without changing stored measurements. | Planned |
| Progress photos | Allow one optional photo per measurement angle (front, side, back). Support permission denial, continuing without a photo, previewing/replacing/removing a draft photo, and private local storage. Deleting a measurement deletes its photos. A saved photo opens a same-angle gallery across measurements with date, weight, body-fat percentage, and muscle mass for the selected record; resolve all values from that record, not prototype placeholders. | Planned |
| Body charts | Provide a single-metric time series for every supported metric, with 7-day, 30-day, 90-day, 6-month, and 1-year ranges, plus latest, average, minimum, and maximum. Selecting a point identifies its measurement and can open that record. Provide no-data states and do not combine incompatible units on a misleading scale. | Planned; populated design examples are strongest for weight, with no-data states for other metrics |
| Profile and preferences | Provide optional profile inputs used by calculations and a persisted unit preference. Keep profile and language preferences local; do not solicit calculation-only profile inputs unless the user enables that calculation. | Planned |
| Routines | Create reusable templates without weekday scheduling; browse the local exercise catalog and create custom exercises. Repeating a past routine starts a new session with prior values as editable, incomplete suggestions and leaves history unchanged. | Planned |
| Exercise guides | Bundle selected Yuhonas Free Exercise DB still JPG poses with localized instructions for offline use; custom exercises can have a description and optional local media. Exercise details include a summary, technique cues, and per-exercise history/records, including an empty-history state. Replace schematic prototype poses with selected catalog assets before delivery. | Planned |
| Sessions | Support routine-based and unplanned sessions; log sets, reps, load, optional RPE/RIR, duration, rest, distance where applicable, and notes. Keep an active session resumable while navigating, pause/recover it, and show a persistent mini-player. The final report is editable; save only completed sets. Session results do not silently alter a routine. After replacing an exercise, let the user keep the routine, update it, or save a new one. Allow up to five optional local session photos. Show heart rate only when data is already available for that session; no health integration is part of the MVP. | Planned |
| Activity and workout calendar | Show recent sessions and activity summaries, plus a navigable monthly calendar with recorded workout days, selected-day details, and a streak. A blank calendar day is not evidence that the user rested; confirm the source of any displayed rest-day total before implementation. | Planned |
| Frequency | Show sessions per week and exercise frequency over selectable periods; keep frequency summaries consistent with the activity history and recorded sessions. | Planned |
| Encrypted backup | Password-protected JSON export/import with profile, measurements, routines, sessions, and compressed attached progress/workout photos. Include destination selection, import preview, conflict review, and recoverable error/success states. Validate before applying; cancellation or failure must not change local data. Exclude credentials and Sentry settings/events. | Planned |
| Localization | Support English, Spanish, and Portuguese. Follow the system language by default, allow a manual choice in app settings, and fall back to English when the system language is unsupported. The prototype may show one locale; all shipped user-facing text must be localized. | Planned; language settings represented in FigCraft |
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
| 2026-12-08 | Measurement photo gallery design | Added previous/selected/next same-angle gallery states, centered reusable chevrons, and a reusable per-record composition summary (weight, body-fat percentage, and muscle mass) to the in-review FigCraft prototype. The app version and implementation status remain unchanged. |
| 2026-12-08 | Impulso prototype scope reconciled | Expanded the planned MVP to cover the designed activity calendar, detailed workout lifecycle and routine-change choices, measurement-photo capture/preview/deletion states, profile/unit behavior, chart ranges and empty states, and attached workout photos in encrypted backups. No app version or implementation status changed; the prototype remains in review. |
