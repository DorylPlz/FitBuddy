# Spec Delta

## Purpose

Provide a localized FitBuddy interface in English, Spanish, and Portuguese, with system-language defaults and a user-controlled language preference.

## ADDED Requirements

### Requirement: User-facing interface supports the required languages

The system SHALL provide localized user-facing interface text in English (`en`), Spanish (`es`), and Portuguese (`pt`). Code, identifiers, comments, and technical documentation SHALL remain in English.

#### Scenario: User views a supported interface

- **WHEN** the active language is English, Spanish, or Portuguese
- **THEN** FitBuddy displays all user-facing navigation, settings, fitness, privacy, and backup text in that language

#### Scenario: User-entered content is displayed

- **WHEN** the user views a routine name, exercise name, note, or other user-entered content
- **THEN** FitBuddy preserves and displays that content as entered rather than translating it

### Requirement: System language is the default

The system SHALL use the device's system language by default when it is supported, and SHALL fall back to English when the system language is unsupported.

#### Scenario: Device language is supported

- **WHEN** no manual language preference has been selected and the device language is English, Spanish, or Portuguese
- **THEN** FitBuddy uses the matching language

#### Scenario: Device language is unsupported

- **WHEN** no manual language preference has been selected and the device language is unsupported
- **THEN** FitBuddy uses English

### Requirement: User can change the language in app settings

The system SHALL let the user choose English, Spanish, Portuguese, or the system default from the app's settings and SHALL apply the selection throughout the interface.

#### Scenario: User selects a language manually

- **WHEN** the user chooses English, Spanish, or Portuguese in settings
- **THEN** FitBuddy applies that language to the interface and persists the preference locally across launches

#### Scenario: User chooses the system default

- **WHEN** the user selects the system default in settings
- **THEN** FitBuddy follows the current device language when supported and uses English otherwise

#### Scenario: System language changes while system default is selected

- **WHEN** the device language changes while FitBuddy is set to the system default
- **THEN** FitBuddy updates the interface to the newly supported system language, or English if it is unsupported

### Requirement: Locale-sensitive values follow the active language

The system SHALL format locale-sensitive dates, numbers, and other displayed values using the active language without changing stored fitness data.

#### Scenario: User changes the display language

- **WHEN** the user changes the active language
- **THEN** FitBuddy updates locale-sensitive formatting without modifying measurements, routines, sessions, or notes
