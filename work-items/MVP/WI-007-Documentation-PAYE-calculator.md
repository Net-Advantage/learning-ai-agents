# WI-007: Documentation - PAYE Calculator
Date: 2026-03-28
Source: specs/functional/PAYE-calculator.spec.md (Version unversioned)
Architecture: MVP
Layer: Documentation
Parent: WI-001

Given the completed PAYE calculator feature,
when a developer or reviewer opens the project documentation,
then they should understand the feature scope, assumptions, calculation basis, and how to run the application locally.

## Scope
Create and update the documentation needed to explain the PAYE calculator feature, including the calculator purpose, supported inputs, assumptions, example output, and local run instructions.
Keep the documentation aligned with the implementation that is being planned by the other work items.

## Requirements Mapping
- REQ-001: Document the purpose of the calculator and the monthly breakdown it produces
- REQ-002: Document the IRD 2025/26 rate basis
- REQ-003: Document the supported annual salary and KiwiSaver inputs
- REQ-004: Document the income-tax calculation approach at a high level
- REQ-005: Document the KiwiSaver calculation approach at a high level
- REQ-006: Document the ACC levy assumption and cap
- REQ-007: Document the monthly outputs and rounding behavior
- REQ-008: Document the calculator's explicit assumptions and exclusions

## Tasks
- [ ] Add a feature-focused README section or project README entry describing the calculator purpose and scope
- [ ] Document the supported input fields, default values, and allowed KiwiSaver rates
- [ ] Document the calculator's assumptions and out-of-scope PAYE scenarios
- [ ] Document the example monthly output using the spec's example scenario
- [ ] Document local development, test execution, and static build usage
- [ ] Document the source references to IRD tax and ACC levy information

## Dependencies
- Depends on: WI-005
- Blocks: none

## Acceptance Criteria
- [ ] Documentation explains what the calculator does and does not do
- [ ] Documentation includes the supported input options and default rate
- [ ] Documentation includes the example salary outcome from the spec
- [ ] Documentation explains how to run the feature locally and how to test it
- [ ] Documentation is consistent with the implemented UI and service behavior

## Test Permutations
**Positive Tests** (Happy Path):
- [ ] A reviewer can follow the README to understand the feature purpose
- [ ] A developer can follow the README to run the app locally

**Negative Tests** (Error Handling):
- [ ] Documentation explicitly warns against unsupported PAYE scenarios
- [ ] Documentation does not imply backend or persistence behavior that is out of scope

**Data Permutations**:
- [ ] Documentation covers the default 3% KiwiSaver rate and other supported rates
- [ ] Documentation covers the example 60,000 salary scenario

**State/Sequence Tests**:
- [ ] Documentation ordering matches the feature flow from input to output
- [ ] Update instructions remain understandable after future content edits

## Technical Notes
- Keep the documentation aligned with the exact behavior and terminology used in the implementation.
- Include the spec's example and assumptions so the feature scope remains clear.
- If component-level docs are added later, keep them lightweight and purpose-driven.

## Definition of Done
- [ ] All tasks completed
- [ ] Code follows architecture spec patterns
- [ ] Unit tests written and passing
- [ ] Code review completed
- [ ] Documentation updated

