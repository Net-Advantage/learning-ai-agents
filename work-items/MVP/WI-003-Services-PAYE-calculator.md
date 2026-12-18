# WI-003: Services - PAYE Calculator
Date: 2026-03-28
Source: specs/functional/PAYE-calculator.spec.md (Version unversioned)
Architecture: MVP
Layer: Services
Parent: WI-001

Given valid PAYE calculator inputs,
when the calculator service performs a calculation,
then it shall return the annual and monthly deductions and take-home pay using the spec-defined NZ rates and rounding rules.

## Scope
Implement the pure calculation logic for income tax, KiwiSaver employee contributions, ACC earners' levy, monthly breakdowns, and basic input validation.
This layer owns the feature's business rules and must remain framework-agnostic and testable in isolation.

## Requirements Mapping
- REQ-002: Use the 1 April 2025 to 31 March 2026 tax year rates
- REQ-003: Apply the selected KiwiSaver rate with 3% as the default option
- REQ-004: Calculate income tax using progressive brackets
- REQ-005: Calculate annual KiwiSaver contribution from annual salary and selected rate
- REQ-006: Calculate ACC levy with the stated cap
- REQ-007: Produce monthly display values rounded to 2 decimal places
- REQ-008: Enforce the calculator's single-salary assumptions and reject out-of-scope input shapes

## Tasks
- [ ] Implement progressive income tax calculation across all bracket ranges in the spec
- [ ] Implement KiwiSaver calculation using the supported rate set
- [ ] Implement ACC levy calculation with the earnings cap and maximum levy cap
- [ ] Implement annual-to-monthly conversion and 2-decimal rounding for display values
- [ ] Implement input validation for non-numeric, negative, and otherwise invalid salary values
- [ ] Return a single calculation result object containing annual and monthly values

## Dependencies
- Depends on: WI-002
- Blocks: WI-005, WI-006

## Acceptance Criteria
- [ ] The service returns the expected monthly breakdown for the example salary in the spec
- [ ] The service correctly handles bracket transitions at each tax threshold
- [ ] The service caps ACC levy calculations at the specified maximum earnings threshold
- [ ] Invalid input is rejected with clear, testable error behavior
- [ ] The service contains no React, DOM, or storage dependencies

## Test Permutations
**Positive Tests** (Happy Path):
- [ ] Typical salary produces correct tax, KiwiSaver, ACC, and take-home values
- [ ] Example salary of 60,000 matches the specification example within rounding tolerance
- [ ] Each supported KiwiSaver rate produces the expected deduction amount

**Negative Tests** (Error Handling):
- [ ] Negative salary values throw the expected validation error
- [ ] NaN or non-finite salary inputs are rejected
- [ ] Unsupported KiwiSaver rates are rejected

**Data Permutations**:
- [ ] Salary values below and above each tax threshold produce the correct bracket behavior
- [ ] Salary values below and above the ACC cap produce correct levy behavior
- [ ] Minimum, typical, and very high salary values are handled

**State/Sequence Tests**:
- [ ] Repeated calculations with the same input return the same result
- [ ] Changing only the KiwiSaver rate updates only the KiwiSaver-related outputs
- [ ] Changing salary inputs recalculates all dependent outputs

## Technical Notes
- Keep the calculation functions pure and deterministic.
- Use explicit constants for tax thresholds and rates rather than embedded magic numbers.
- Round only at the display-output boundary so intermediate calculations remain stable.

## Definition of Done
- [ ] All tasks completed
- [ ] Code follows architecture spec patterns
- [ ] Unit tests written and passing
- [ ] Code review completed
- [ ] Documentation updated

