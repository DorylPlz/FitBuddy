# Tasks

## 1. FigCraft UX design

- [ ] 1.1 Design the dashboard, progress/body-composition, measurement/photo, routine, active-session, frequency, exercise-detail/demo/history/instructions, privacy/backup, and language-selection flows in FigCraft; verify that all specified metrics and actions are represented.
- [ ] 1.2 Document components, empty/error states, permissions, and navigation in FigCraft; review the prototype with the user and obtain approval before implementing UI.
- [ ] 1.3 Confirm the Portuguese locale scope and approve the system-default/manual language-selection behavior before implementation.
- [x] 1.4 Select and document the Yuhonas Free Exercise DB source, Unlicense, and offline-delivery approach for the exercise reference images.

## 2. Privacy foundation and local persistence

- [ ] 2.1 Correct Sentry configuration to report sanitized errors only, with no PII, logs, breadcrumbs, session replay, attachments, or user content; verify with synthetic sentinel values that none appear in events.
- [ ] 2.2 Select and document Expo SDK 58-compatible local storage, automatic-backup exclusions, and photo lifecycle; verify local persistence and the absence of network requests containing user data.
- [ ] 2.3 Define the versioned local schema for profile, preferences, measurements, photos, exercises, routines, sessions, and sets; verify the initial migration and persistence tests without record loss.
- [ ] 2.4 Establish unit-test infrastructure and conventions for domain/persistence rules, consulting Expo SDK 58 documentation before choosing dependencies; verify a sample domain test runs without changing existing behavior.
- [ ] 2.5 Add English, Spanish, and Portuguese locale resources; resolve system language, English fallback, manual settings choice, local persistence, and locale-aware formatting; verify every user-facing string is localized.

## 3. Body-composition tracking

- [ ] 3.1 Implement domain rules for partial measurements, units, conversion, BMI, and optional Mifflin–St Jeor BMR; verify calculations, missing inputs, and sources with unit tests.
- [ ] 3.2 Implement measurement creation, editing, history, and deletion, including optional local photos by angle; verify persistence, photo deletion, and repository tests.
- [ ] 3.3 Implement charts for each metric with ranges, summaries, and legible unit comparisons; verify synthetic-data scenarios and compare the Android UI with FigCraft.

## 4. Routines and workout tracking

- [ ] 4.1 Import a pinned Yuhonas Free Exercise DB snapshot and selected JPG pose images; retain provenance and license records, provide reviewed English/Spanish/Portuguese text, and keep any source credit optional. Keep custom exercises' brief description and optional user-provided local media; verify catalog browsing works offline.
- [ ] 4.2 Implement reusable routines independent of weekdays and preserve prior sessions when editing a template; verify flows and domain/persistence tests.
- [ ] 4.3 Implement active sessions and logging for sets, reps, load, intensity, time, rest, distance, and notes as applicable; verify routine-based and unplanned sessions on Android.
- [ ] 4.4 Implement history and charts for sessions per week and exercise frequency; verify aggregations with synthetic data and visually compare with FigCraft.
- [ ] 4.5 Implement exercise details with the available still-image reference poses, summary, historical performance, and brief technique instructions; verify locale coverage, offline rendering, single-image fallback, and per-exercise history.

## 5. Encrypted backup and import

- [ ] 5.1 Implement the MacroBuddy-compatible JSON envelope using the specified key derivation and encryption without persisting the password; verify encryption, authentication, fresh nonce/salt, and wrong-password behavior with cryptographic tests.
- [ ] 5.2 Implement user-initiated export with portable data and compressed photos, excluding credentials and Sentry settings/events; verify envelope round trips and photo references.
- [ ] 5.3 Implement import selection, validation, staging, and conflict review; verify cancellation, corrupt files, and wrong passwords leave local data unchanged, and confirmed decisions are applied.
- [ ] 5.4 Implement the approved FigCraft export/import screens; verify save/share, cancel, and restore on Android, and compare the screens with FigCraft.

## 6. Integrated review and release

- [ ] 6.1 Run lint, typecheck, and available tests; record results without changing existing tests unless an approved change made them obsolete.
- [ ] 6.2 Exercise complete flows in the Android development environment and compare implemented screens with FigCraft; verify measurements, photos, routines, sessions, charts, backup, privacy, localization, and Sentry using synthetic data.
- [ ] 6.3 After explicit release approval and acceptance completion, update `package.json`, `package-lock.json`, `app.json`, and `ROADMAP.md` together to `0.1.0`; verify `x` is unchanged and version records match.

## Workflow follow-up

- For `0.2.0`, first verify in official documentation which metrics and permissions are available locally through Samsung Health/Health Connect; implement only data compatible with the local-only policy.
- Evaluate Smart Fit only through an official integration that respects the privacy boundary; if it requires sending data or credentials off-device, keep it out of scope.
- Plan iOS feature compatibility for `0.3.0`, preserving local storage and platform-specific adapters.
- Keep the roadmap current as tasks are completed; incrementing `x` requires explicit user instruction.
