# WI-006: Testing - PAYE Calculator
Date: 2026-03-28
Source: specs/functional/PAYE-calculator.spec.md (Version unversioned)
Architecture: MVP
Layer: Testing
Parent: WI-001

As a developer,
I want comprehensive test coverage for the PAYE calculator,
so that the feature behaves correctly for valid inputs, invalid inputs, and boundary conditions.

## Scope
Create the Vitest test suite for the PAYE calculator's service logic and React component behavior.
This work item covers positive, negative, boundary, and sequence scenarios, with emphasis on the calculation rules and the user-facing monthly breakdown.

## Requirements Mapping
- REQ-001: Verify the calculator renders and presents a monthly breakdown
- REQ-002: Verify the calculation logic uses the correct tax year assumptions
- REQ-003: Verify the supported KiwiSaver options and default selection
- REQ-004: Verify progressive income tax calculation across all brackets
- REQ-005: Verify KiwiSaver calculation behavior
- REQ-006: Verify ACC levy cap behavior
- REQ-007: Verify monthly rounding and displayed values
- REQ-008: Verify out-of-scope inputs and assumptions are handled consistently

## Tasks
- [ ] Set up and organize service tests for tax, KiwiSaver, ACC, and monthly conversion logic
- [ ] Add component tests for rendering, input interaction, validation feedback, and result display
- [ ] Add boundary tests for tax bracket transitions and the ACC earnings cap
- [ ] Add negative tests for invalid salary values and unsupported rate values
- [ ] Add accessibility-oriented interaction tests such as keyboard navigation and error announcements
- [ ] Ensure the test suite matches the feature's expected example output and rounding behavior

## Dependencies
- Depends on: WI-002, WI-003, WI-005
- Blocks: WI-008

## Acceptance Criteria
- [ ] The test suite covers the example salary scenario from the spec
- [ ] The test suite covers negative input and boundary scenarios
- [ ] The test suite validates the supported KiwiSaver rate choices
- [ ] The test suite verifies the ACC cap and tax-bracket transitions
- [ ] The test suite runs cleanly in the MVP test toolchain

## Test Permutations
**Positive Tests** (Happy Path):
- [ ] Typical salary produces the expected monthly deductions and take-home pay
- [ ] Example salary of 60,000 produces the documented approximate monthly output
- [ ] Each supported KiwiSaver rate is accepted and calculated correctly

**Negative Tests** (Error Handling):
- [ ] Negative salary input throws or displays the expected validation error
- [ ] Empty salary input does not calculate a result
- [ ] Unsupported KiwiSaver rate values are rejected
- [ ] Non-numeric input is rejected

**Data Permutations**:
- [ ] Salaries just below, at, and just above each tax bracket threshold are covered
- [ ] Salaries just below, at, and just above the ACC levy cap threshold are covered
- [ ] Minimum, typical, and high-income scenarios are covered

**State/Sequence Tests**:
- [ ] Changing the rate after entering a salary updates the displayed results
- [ ] Clearing and re-entering the salary resets and recalculates correctly
- [ ] Repeated calculations with the same inputs remain stable

## Technical Notes
- Use Vitest with React Testing Library and jsdom as required by the MVP spec.
- Prefer deterministic assertions against exact values or tightly bounded rounding where the spec states approximate examples.
- Keep tests focused on observable behavior rather than implementation details.

## Definition of Done
- [ ] All tasks completed
- [ ] Code follows architecture spec patterns
- [ ] Unit tests written and passing
- [ ] Code review completed
- [ ] Documentation updated

