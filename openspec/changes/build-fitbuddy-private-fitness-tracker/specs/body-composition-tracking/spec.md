# Spec Delta

## Purpose

Allow users to record and review body-composition trends using manual measurements, derived indicators, and a private visual log.

## ADDED Requirements

### Requirement: User can record partial body measurements
The system SHALL let the user save a dated measurement with any supported values present and identify each value's source.

#### Scenario: User records only available values
- **WHEN** the user saves a measurement with at least one value and a date
- **THEN** FitBuddy stores the entered values and source while leaving other metrics empty

#### Scenario: User records body-composition values
- **WHEN** the user enters weight, body-fat percentage, fat mass, muscle mass, skeletal muscle mass, body-water mass or percentage, bone mass, visceral fat, height, or basal metabolic rate
- **THEN** FitBuddy stores each value with its unit and measurement date

### Requirement: BMI is derived from available height and weight
The system SHALL calculate BMI locally from a measurement's weight and the user's available height without overwriting a manually entered or imported BMI.

#### Scenario: Weight and height are available
- **WHEN** the user views a measurement with a valid weight and height
- **THEN** FitBuddy displays a locally calculated BMI and identifies it as calculated

#### Scenario: Height is unavailable
- **WHEN** the user views a measurement without a valid height
- **THEN** FitBuddy does not calculate BMI and continues to display other available metrics

### Requirement: Basal metabolic rate calculation is optional
The system SHALL calculate basal metabolic rate with Mifflin–St Jeor only after the user opts in and provides the formula's required profile inputs.

#### Scenario: User enables basal metabolic rate calculation
- **WHEN** the user enables the calculation and provides the required age, formula sex parameter, height, and weight
- **THEN** FitBuddy calculates and stores an estimated value locally with its calculation source

#### Scenario: User declines to provide calculation inputs
- **WHEN** the user leaves the calculation disabled or omits a required input
- **THEN** FitBuddy does not request the missing inputs for this purpose and still allows manual entry or import of basal metabolic rate

#### Scenario: User records a manual BMR value
- **WHEN** the user enters a BMR value without enabling the Mifflin–St Jeor calculation
- **THEN** FitBuddy stores it as manual or imported data and does not treat it as a calculated estimate

### Requirement: User can attach optional progress photos
The system SHALL allow up to one optional photo for each front, side, and back angle on a measurement and SHALL keep those photos in local app storage.

#### Scenario: User saves a measurement with selected angles
- **WHEN** the user attaches photos for one or more angles
- **THEN** FitBuddy associates each photo with its angle and measurement without requiring the other angles

#### Scenario: User saves a measurement without photos
- **WHEN** the user saves a measurement without selecting photos
- **THEN** FitBuddy saves the measurement without prompting for or creating photos

#### Scenario: User declines photo-library or camera permission
- **WHEN** the user declines or cannot grant a required photo permission
- **THEN** FitBuddy allows the user to continue without a photo and save the measurement

#### Scenario: User previews a selected photo before saving
- **WHEN** the user selects an image for a measurement angle
- **THEN** FitBuddy shows it as a draft associated with that measurement and angle and lets the user keep, replace, or remove it before saving

### Requirement: User can browse saved photos by measurement and angle
The system SHALL let the user open a saved photo and browse photos for the same angle across measurements, with the selected measurement's date, weight, body-fat percentage, and muscle mass.

#### Scenario: User browses a saved front photo
- **WHEN** the user opens a saved photo from a measurement
- **THEN** FitBuddy shows the selected photo and its measurement summary and lets the user browse other saved photos for that same angle

#### Scenario: A browsed measurement has no photo for the selected angle
- **WHEN** a measurement has no saved photo for the currently selected angle
- **THEN** FitBuddy does not display a photo from another angle or measurement as if it belonged to that record

### Requirement: User can review metric trends
The system SHALL provide a time-series chart for every supported body metric and a date-range filter without combining incompatible units on a misleading scale.

The range selector SHALL include 7 days, 30 days, 90 days, 6 months, and 1 year. The chart SHALL provide an empty state when the selected metric and range contain no values.

#### Scenario: User selects a metric and date range
- **WHEN** the user selects any supported metric and a time range
- **THEN** FitBuddy plots the available values for that metric and range

#### Scenario: User selects a chart point
- **WHEN** the user selects a plotted measurement
- **THEN** FitBuddy identifies that measurement and provides access to its record

#### Scenario: Selected metric has no values
- **WHEN** the selected metric has no values in the selected range
- **THEN** FitBuddy shows an empty state and does not fabricate chart values or summary statistics

#### Scenario: User reviews summary statistics
- **WHEN** the selected range contains values
- **THEN** FitBuddy shows the latest value, average, minimum, and maximum for the selected metric

#### Scenario: User compares metrics with different units
- **WHEN** the user adds metrics with different units to a comparison
- **THEN** FitBuddy presents them using separate, labeled scales or separate aligned charts

### Requirement: User can select measurement units
The system SHALL support metric and imperial display units and SHALL preserve the underlying measurement value when the user changes the display preference.

#### Scenario: User changes the unit preference
- **WHEN** the user switches between metric and imperial units
- **THEN** FitBuddy converts compatible displayed values without changing the stored physical measurement or its original precision
