# WI-005: Components - PAYE Calculator
Date: 2026-03-28
Source: specs/functional/PAYE-calculator.spec.md (Version unversioned)
Architecture: MVP
Layer: Components
Parent: WI-001

Given the PAYE calculator feature,
when a user enters an annual salary and selects a KiwiSaver rate,
then the UI shall render the calculated monthly deductions and take-home pay using the service layer.

## Scope
Build the React components for the PAYE calculator user interface, including the input form, KiwiSaver rate selector, calculate/reset actions if needed, validation messaging, and results display.
This work item must delegate all tax logic to the service layer.

## Requirements Mapping
- REQ-001: Provide the calculator experience and monthly breakdown output
- REQ-003: Allow selection of the supported KiwiSaver rates with 3% as the default
- REQ-007: Display monthly gross salary, PAYE, KiwiSaver, ACC levy, and take-home pay
- REQ-008: Keep the interaction limited to the single-salary calculator scenario

## Tasks
- [ ] Create the top-level calculator component and compose the feature subcomponents
- [ ] Create an annual salary input component with accessible label and validation feedback
- [ ] Create a KiwiSaver rate selector with the allowed rate options and default state
- [ ] Create a results component for the monthly breakdown values
- [ ] Wire component state to the calculation service and handle empty or invalid states
- [ ] Ensure keyboard and screen-reader friendly semantics are used throughout the form

## Dependencies
- Depends on: WI-002, WI-003, WI-004
- Blocks: WI-006, WI-007, WI-008

## Acceptance Criteria
- [ ] The user can enter a salary and select a supported KiwiSaver rate
- [ ] The default KiwiSaver rate is 3%
- [ ] The UI displays the monthly breakdown after a valid calculation
- [ ] Invalid input states show clear validation feedback
- [ ] Components do not embed calculation logic beyond basic orchestration

## Test Permutations
**Positive Tests** (Happy Path):
- [ ] Rendering with valid props shows the calculator form
- [ ] Selecting each supported rate updates the control state
- [ ] Submitting a valid salary shows the monthly result values

**Negative Tests** (Error Handling):
- [ ] Invalid salary input shows a validation message
- [ ] Empty salary input does not produce a calculation result
- [ ] Unsupported interaction paths do not break rendering

**Data Permutations**:
- [ ] Typical, low, and high salary values are accepted by the form
- [ ] Minimum and maximum supported KiwiSaver rates can be selected

**State/Sequence Tests**:
- [ ] Changing salary then rate updates the displayed results in sequence
- [ ] Clearing the input returns the UI to its initial state
- [ ] Keyboard navigation reaches all interactive controls in a logical order

## Technical Notes
- Follow the MVP guidance to keep business logic out of the component layer.
- Use semantic HTML, TypeScript-typed props, and accessible form labels.
- Keep the component tree shallow and composable so testing remains straightforward.

## Definition of Done
- [ ] All tasks completed
- [ ] Code follows architecture spec patterns
- [ ] Unit tests written and passing
- [ ] Code review completed
- [ ] Documentation updated

