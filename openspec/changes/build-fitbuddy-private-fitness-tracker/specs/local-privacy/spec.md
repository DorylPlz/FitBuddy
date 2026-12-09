# Spec Delta

## Purpose

Define the user's control and privacy boundary for fitness data stored on the device, including the narrowly scoped error reports sent to Sentry.

## ADDED Requirements

### Requirement: Fitness data remains on the device
The system SHALL store measurements, profile inputs, routines, workout records, and progress photos on the device and SHALL NOT transmit their contents to FitBuddy-operated services or analytics.

#### Scenario: User records fitness data offline
- **WHEN** the user creates or views a measurement, photo, routine, or workout record
- **THEN** FitBuddy stores and reads it locally without sending its contents over the network

#### Scenario: User explicitly exports a backup
- **WHEN** the user completes an encrypted export and chooses a destination
- **THEN** FitBuddy provides the encrypted file only through that user-initiated action and does not upload it automatically

### Requirement: Automatic cloud backup is disabled for fitness data
The system SHALL exclude FitBuddy fitness data and photos from automatic operating-system cloud backup.

#### Scenario: Operating system backs up application data
- **WHEN** the operating system performs an automatic application backup
- **THEN** FitBuddy's measurements, profile inputs, workout records, routines, and photos are excluded

### Requirement: Sentry reports sanitized errors only
The system SHALL send only sanitized error reports to Sentry and SHALL NOT send health values, photos, profile inputs, credentials, user identifiers, screen content, user-entered text, logs, or navigation breadcrumbs.

#### Scenario: An application error is reported
- **WHEN** an error is sent to Sentry
- **THEN** the report contains only an allow-listed error category and sanitized technical context, with sensitive values removed

#### Scenario: A log or breadcrumb is produced
- **WHEN** the application produces a console log, navigation event, or user-action breadcrumb
- **THEN** that data is not transmitted to Sentry

### Requirement: User can remove locally stored records
The system SHALL allow the user to delete individual fitness records and their attached photos from local storage.

#### Scenario: User deletes a measurement with photos
- **WHEN** the user confirms deletion of a measurement
- **THEN** the measurement and its attached photos are removed from FitBuddy's local storage
