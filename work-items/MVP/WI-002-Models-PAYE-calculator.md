# WI-002: Models - PAYE Calculator
Date: 2026-03-28
Source: specs/functional/PAYE-calculator.spec.md (Version unversioned)
Architecture: MVP
Layer: Models
Parent: WI-001

Given the PAYE calculator feature,
when the application needs to represent supported inputs, rate choices, and calculation outputs,
then the model layer shall expose typed, immutable structures that the services and components can use consistently.

## Scope
Define the TypeScript data structures, literal unions, constants, and validation-friendly shapes used by the PAYE calculator.
This work item covers the model contract only; it does not implement any calculations or UI behavior.

## Requirements Mapping
- REQ-002: Model the fixed tax year assumptions as constants or configuration values
- REQ-003: Model the supported KiwiSaver contribution rates and default rate
- REQ-004: Support tax bracket representation needed for progressive income tax calculation
- REQ-005: Represent annual salary and contribution inputs
- REQ-006: Represent ACC levy cap and levy threshold values
- REQ-007: Represent monthly output fields for display
- REQ-008: Represent the calculator as a single-salary scenario without tax-code-specific inputs

## Tasks
- [x] Define a `KiwiSaverRate` union for the allowed rates: 3, 4, 6, 8, and 10
- [x] Define input types for annual salary and selected KiwiSaver rate
- [x] Define output types for annual and monthly breakdown values
- [x] Define a tax bracket model suitable for progressive bracket processing
- [x] Define constants for the 2025/26 tax year thresholds, rates, and ACC levy cap
- [x] Add any runtime-friendly type guards or validation helpers needed by the service layer

## Dependencies
- Depends on: none
- Blocks: WI-003, WI-005, WI-006

## Acceptance Criteria
- [x] The model layer contains all shared types required by the feature
- [x] Supported KiwiSaver rates are constrained to the values in the spec
- [x] Tax-bracket and ACC constants are available without hard-coding them inside components
- [x] Model definitions are framework-agnostic and contain no React dependencies
- [x] Model types support clear mapping from annual inputs to monthly outputs

## Test Permutations
**Positive Tests** (Happy Path):
- [x] Valid model instances can be created for a normal salary and a supported KiwiSaver rate
- [x] The default KiwiSaver rate can be represented as 3%

**Negative Tests** (Error Handling):
- [x] Unsupported KiwiSaver rates are rejected by the type system or runtime guards
- [x] Negative salary values are not representable in valid model input shapes

**Data Permutations**:
- [x] Model definitions support small, typical, and large salary values
- [x] Model definitions support the minimum and maximum supported KiwiSaver rates

**State/Sequence Tests**:
- [x] Input model to output model shape is stable across repeated calculations
- [x] Changing the selected KiwiSaver rate produces a distinct input state

## Technical Notes
- Keep models immutable and simple so they can be reused by services and components.
- Prefer named exports and colocated constants for the tax-year thresholds and supported rate values.
- Do not embed any UI formatting logic in this layer.

## Definition of Done
- [x] All tasks completed
- [x] Code follows architecture spec patterns
- [x] Unit tests written and passing
- [ ] Code review completed
- [ ] Documentation updated

