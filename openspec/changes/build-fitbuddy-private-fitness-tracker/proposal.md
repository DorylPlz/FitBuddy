# Proposal

## Why

FitBuddy is currently the Expo starter application and does not yet support fitness tracking. This change defines its first useful, privacy-first release: locally managed body-composition history and workout tracking, with a FigCraft design review before implementation.

## What Changes

- Define the Android-first `0.1.0` MVP: manual body measurements and history charts, optional progress photos, reusable routines, workout-session logging, exercise-frequency charts, and exercise detail guides with offline reference images, localized instructions, and history.
- Support English, Spanish, and Portuguese, default to the system language when supported, and let the user change the language in app settings.
- Keep app data and photos on the device. Add user-initiated encrypted JSON export and import, including attached photos; exclude credentials and diagnostics settings.
- Make TMB calculation optional using Mifflin–St Jeor; collect its additional profile inputs only when enabled. Support metric and imperial units.
- Restrict Sentry to sanitized error reports. The current starter layout enables `sendDefaultPii` and logs; these settings must be corrected before storing real user data.
- Create a project roadmap that tracks status and app versions. Set the current baseline to `0.0.0`; the first planned feature release is `0.1.0`, not yet shipped.
- Require UX screens and component patterns to be designed and reviewed in the local FigCraft workspace before implementing UI. Keep business logic separate from UI and follow Atomic Design.
- Plan Samsung Health local/on-device integration for a later minor version. Add Smart Fit only if an official integration can meet the local-only data policy. Plan iOS support after Android MVP foundations.

## Capabilities

### New Capabilities

- `local-privacy`: On-device data ownership, privacy boundaries, and sanitized errors-only diagnostics.
- `body-composition-tracking`: Dated measurements, optional front/side/back photos, calculations, history and comparison charts.
- `workout-tracking`: Reusable routines, the Yuhonas Free Exercise DB offline catalog with still JPG poses and localized instructions, session/set logging, exercise history, and workout-frequency history.
- `encrypted-data-backup`: User-controlled password-protected JSON export/import, including attached photos.
- `app-localization`: Localized interface and user-selectable language preference.
- `release-roadmap`: Project roadmap states and the `x.y.z` versioning rules linked to app configuration.

### Modified Capabilities

None. No existing OpenSpec capabilities were found.

## Impact

- Product UI and navigation in `src/app/`, with non-route components and domain logic kept outside route files.
- Locally bundled exercise reference images, localized technique instructions, source/license provenance, and per-exercise history summaries.
- English, Spanish, and Portuguese localization resources, plus a persisted language preference and settings entry.
- New local persistence, photo storage, charting, and encrypted-backup boundaries; exact SDK-compatible dependencies and storage protections are to be evaluated during design.
- Sentry initialization in `src/app/_layout.tsx`; the current starter configuration sends default PII and enables logs.
- `package.json`, `app.json`, and `ROADMAP.md` for coordinated release-version tracking. No version bump is part of this planning change.
- Android-first health-data permissions and integration evaluation; later iOS work must use platform-specific adapters without changing the local-only policy.
