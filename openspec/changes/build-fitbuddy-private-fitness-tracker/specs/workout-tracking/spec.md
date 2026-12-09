# Spec Delta

## Purpose

Allow users to create reusable routines and record workout sessions with enough detail to review performance and frequency over time.

## ADDED Requirements

### Requirement: User can create reusable routine templates
The system SHALL let the user create, edit, organize, and delete reusable routines without assigning them to weekdays or calendar dates.

#### Scenario: User creates a routine
- **WHEN** the user saves a routine with a name and one or more exercises
- **THEN** FitBuddy stores it as a reusable template independent of a weekly schedule

#### Scenario: User edits a routine after training
- **WHEN** the user edits a routine template
- **THEN** prior completed workout sessions remain unchanged

#### Scenario: User repeats a previous routine
- **WHEN** the user starts a new session by repeating a saved routine or a past session
- **THEN** FitBuddy prefills the prior exercises and performance values as editable suggestions, leaves all sets incomplete, and preserves the prior session

### Requirement: User can choose built-in and custom exercises
The system SHALL provide an offline exercise catalog sourced from Yuhonas' Free Exercise DB, with localized brief instructions and locally bundled still JPG pose images where available. The system SHALL let the user create custom exercises with a brief description and optional user-provided local demonstration media for use in routines and sessions. Built-in still poses MUST NOT be represented as animated demonstrations.

#### Scenario: User adds a catalog exercise
- **WHEN** the user searches or browses the local catalog and selects an exercise
- **THEN** FitBuddy adds that exercise to the selected routine or session without a network request

#### Scenario: User creates a custom exercise
- **WHEN** the user defines and saves an exercise with a name and optional description or local demonstration GIF
- **THEN** FitBuddy makes that exercise available in future routines and sessions

#### Scenario: User opens a built-in exercise guide offline
- **WHEN** the user opens a catalog exercise while the device is offline
- **THEN** FitBuddy shows its locally available still pose image(s) and concise instructions in the active app language without a network request, and does not imply that still poses depict continuous movement

#### Scenario: Built-in exercise has only one pose image
- **WHEN** a catalog exercise has only one available pose image
- **THEN** FitBuddy shows that image with the exercise instructions and does not fabricate an animation or block exercise use

### Requirement: FitBuddy preserves exercise source and license provenance
The system SHALL retain the upstream Free Exercise DB source commit and Unlicense information for imported catalog data and images.

#### Scenario: Maintainer reviews the exercise catalog license
- **WHEN** a maintainer reviews or updates imported exercise assets
- **THEN** the source commit and Unlicense record are available in the repository, and any conflicting per-asset rights information is reviewed before shipping

#### Scenario: Custom exercise has no demonstration media
- **WHEN** the user opens a custom exercise without a GIF or other demonstration media
- **THEN** FitBuddy shows the exercise description and a neutral media placeholder, and still allows the exercise to be used

### Requirement: User can review exercise details and history
The system SHALL provide an exercise detail view that combines a concise summary, available static pose images, technique instructions, and historical performance for that exercise.

#### Scenario: User reviews exercise detail
- **WHEN** the user opens an exercise from the local catalog or a routine
- **THEN** FitBuddy shows relevant muscle groups and equipment, available pose image(s), brief localized instructions, and a summary of recent performance or personal records

#### Scenario: User reviews an exercise's historical performance
- **WHEN** the user views exercise history
- **THEN** FitBuddy displays past logged performance over a selectable period using the metrics recorded for that exercise, without requiring a network request

### Requirement: User can log an active workout session
The system SHALL let the user start a routine or an unplanned session and record actual exercise performance without requiring a scheduled workout day.

#### Scenario: User starts a saved routine
- **WHEN** the user starts a routine
- **THEN** FitBuddy creates a dated workout session from the template and allows actual performance to differ from its targets

#### Scenario: User starts an unplanned session
- **WHEN** the user starts a workout without selecting a routine
- **THEN** FitBuddy allows exercises to be added and recorded in that session

### Requirement: User can record exercise performance
The system SHALL allow each exercise entry to record sets, repetitions, load, intensity, duration, rest time, distance when applicable, and notes.

#### Scenario: User completes a strength exercise
- **WHEN** the user records a set with repetitions, load, and optional RPE or RIR intensity
- **THEN** FitBuddy associates the set with the exercise and active session

#### Scenario: User completes a timed or distance exercise
- **WHEN** the user records duration or distance for an exercise
- **THEN** FitBuddy stores the applicable values without requiring strength-only fields

### Requirement: User can pause and resume an active session
The system SHALL preserve an in-progress workout when the user pauses it or navigates away, and SHALL provide a persistent way to return to that session.

#### Scenario: User pauses and resumes a session
- **WHEN** the user pauses an active session and later returns to it
- **THEN** FitBuddy restores the session's recorded sets and elapsed-time state without adding it to completed history

#### Scenario: User navigates away from an active session
- **WHEN** the user minimizes or leaves the active workout screen
- **THEN** FitBuddy keeps the session available and provides a persistent mini-player entry to resume it

### Requirement: User reviews and saves a completed workout
The system SHALL show an editable session report before saving a workout and SHALL save only completed sets.

#### Scenario: User saves a session with incomplete sets
- **WHEN** the user confirms the final workout report
- **THEN** FitBuddy saves completed sets and does not save incomplete sets as completed performance

#### Scenario: User edits the final report
- **WHEN** the user changes the session title or notes in the report
- **THEN** FitBuddy saves those edits with the session without changing the source routine or past sessions

#### Scenario: User attaches workout photos
- **WHEN** the user adds photos to a workout report
- **THEN** FitBuddy allows up to five optional photos, stores them locally, and associates them with that session

#### Scenario: User replaces an exercise during a routine-based session
- **WHEN** the user replaces an exercise while a session is active
- **THEN** FitBuddy preserves completed sets on the original exercise and applies the replacement only to pending work

#### Scenario: User chooses how to save a changed routine
- **WHEN** the user completes a session after replacing a routine exercise
- **THEN** FitBuddy lets the user save only the workout, update the original routine, or save a new routine, and does not alter past sessions

#### Scenario: Session details include optional heart-rate data
- **WHEN** a locally stored completed session has heart-rate data
- **THEN** FitBuddy may show that data in the session details without requiring a health integration for the MVP

### Requirement: User can review workout frequency
The system SHALL show workout frequency over a selected date range, including sessions per week and frequency by exercise.

#### Scenario: User reviews weekly training frequency
- **WHEN** the user selects a date range in workout history
- **THEN** FitBuddy displays the number of completed sessions per week in that range

#### Scenario: User reviews exercise frequency
- **WHEN** the user opens exercise-frequency analysis for a date range
- **THEN** FitBuddy displays how often each recorded exercise occurred in that range

### Requirement: User can review activity in a workout calendar
The system SHALL provide a navigable monthly calendar of recorded workouts, an activity overview, and details for a selected training day.

#### Scenario: User selects a day with a recorded workout
- **WHEN** the user selects a calendar day with a saved session
- **THEN** FitBuddy shows that day's session summary and provides access to its details

#### Scenario: Calendar day has no recorded workout
- **WHEN** a calendar day has no saved session
- **THEN** FitBuddy does not infer or label that day as a rest day

#### Scenario: User reviews an activity overview
- **WHEN** the user opens the activity overview
- **THEN** FitBuddy shows recent sessions and recorded activity summaries, with navigation to workout history and the calendar
