# Spec Delta

## Purpose

Maintain a versioned record of FitBuddy scope, progress, and feature status, explicitly linked to the configured app version.

## ADDED Requirements

### Requirement: Project roadmap tracks feature status
The project SHALL maintain a root `ROADMAP.md` that records each planned or delivered capability, its release target, acceptance summary, and status.

#### Scenario: A feature is planned or its status changes
- **WHEN** a feature is added to scope or moves between planned, in-progress, blocked, and completed
- **THEN** the roadmap records the feature, its release target, and its updated status

### Requirement: Application and roadmap follow the agreed version format
The project SHALL use `x.y.z` for the app and roadmap, with `x` changing only when the user explicitly authorizes it, `y` increasing for functional releases, and `z` increasing for bug-fix releases. `package.json`, its lockfile, `app.json`, and the roadmap SHALL remain synchronized.

#### Scenario: A functional release is prepared
- **WHEN** a functional release is approved and completed
- **THEN** the roadmap and app version fields are updated to the same `x.y.0` version

#### Scenario: A bug-fix release is prepared
- **WHEN** a release contains bug fixes without new functionality
- **THEN** the roadmap and app version fields are updated to the same `x.y.z` patch version

#### Scenario: A change would increase x
- **WHEN** a proposed version change increments `x`
- **THEN** the version remains unchanged unless the user has explicitly authorized that increment

### Requirement: Planning does not change the shipped app version
The system SHALL preserve the existing app version while roadmap or OpenSpec planning artifacts are being prepared.

#### Scenario: Initial roadmap is created
- **WHEN** the project records its current `0.0.0` configuration and a planned `0.1.0` feature release
- **THEN** `package.json`, `package-lock.json`, and `app.json` remain at `0.0.0` until a release is actually approved and completed
