# Spec Delta

## Purpose

Provide a portable, private way to back up and restore FitBuddy data without an account, FitBuddy server, or automatic transmission.

## ADDED Requirements

### Requirement: User can export an encrypted JSON backup
The system SHALL let the user initiate a password-protected JSON backup whose fitness-data payload is encrypted before the file is created.

#### Scenario: User exports a backup
- **WHEN** the user provides and confirms a valid backup password
- **THEN** FitBuddy creates an encrypted JSON envelope locally and offers it only through the user's chosen save or share destination

#### Scenario: User cancels export
- **WHEN** the user cancels password entry or destination selection
- **THEN** FitBuddy does not create or transmit a backup file

### Requirement: Backup contains portable user data and attached photos
The system SHALL include the user's measurements, profile inputs used by FitBuddy, routines, custom exercises, workout sessions, settings required to interpret those records, and referenced progress and workout photos in the encrypted payload.

#### Scenario: User exports measurements with progress photos
- **WHEN** the user exports data containing front, side, or back photos
- **THEN** FitBuddy includes compressed photo content and its measurement and angle references in the encrypted payload

#### Scenario: User exports sessions with workout photos
- **WHEN** the user exports data containing photos attached to workout reports
- **THEN** FitBuddy includes compressed photo content and its session references in the encrypted payload

#### Scenario: User exports credentials or diagnostics preferences
- **WHEN** the backup is created
- **THEN** FitBuddy excludes credentials, access tokens, Sentry event data, and Sentry configuration

### Requirement: Backup encryption uses the agreed compatible envelope
The system SHALL use a versioned JSON envelope with PBKDF2-HMAC-SHA-256 using 600,000 iterations and a fresh 16-byte salt, and AES-256-GCM using a fresh 12-byte nonce and a 16-byte authentication tag.

#### Scenario: Two backups are created from the same data
- **WHEN** the user exports the same data more than once with the same password
- **THEN** each backup uses fresh cryptographic salt and nonce values

#### Scenario: User chooses a backup password
- **WHEN** the user creates or changes a backup password
- **THEN** FitBuddy requires at least 12 characters, does not store the password, and explains that it cannot be recovered

### Requirement: Import validates and stages data before modifying local records
The system SHALL authenticate, decrypt, validate, and stage an entire backup before applying any imported data to local storage.

#### Scenario: User selects a valid backup
- **WHEN** the user enters the correct password for a structurally valid backup
- **THEN** FitBuddy presents a review of the data and conflicts before applying the import

#### Scenario: User enters a wrong password or selects a damaged backup
- **WHEN** authentication or validation fails
- **THEN** FitBuddy reports a recoverable error and leaves all current local data unchanged

#### Scenario: User cancels import review
- **WHEN** the user cancels before confirming the reviewed import
- **THEN** FitBuddy leaves all current local data unchanged

### Requirement: User can resolve import conflicts
The system SHALL let the user review conflicting records and choose whether to replace, omit, or edit the affected imported data before applying the import.

#### Scenario: User confirms selected conflict resolutions
- **WHEN** the user confirms the import after reviewing its conflicts
- **THEN** FitBuddy applies only the validated data and conflict decisions shown in the review
