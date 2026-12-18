# WI-001: PAYE Calculator - Master Work Item
Date: 2026-03-28
Source: specs/functional/PAYE-calculator.spec.md (Version unversioned)
Architecture: MVP

Given an annual salary and a KiwiSaver contribution rate,
when the user requests a PAYE calculation,
then the calculator shall display a monthly breakdown of gross pay, income tax, KiwiSaver, ACC levy, and take-home pay using the NZ 2025/26 rates.

## Overview
The PAYE calculator provides a simple client-side estimate of New Zealand salary/wage deductions from a single annual salary input.
It is intended to validate the calculator UX and the correctness of the tax logic without requiring any backend services or persisted user data.

## Architecture Decision
- Architecture Type: MVP
- Architecture Spec: /specs/non-functional/architecture-mvp.spec.md
- Rationale: The feature is a static, client-side calculator with no authentication, no persistence, and no server-side processing requirement.
- Migration Path: If later requirements add tax-code support, saved scenarios, multi-user access, or authoritative server-side calculations, the business logic can be ported to a Full architecture backend.

## Architecture Alignment
This feature aligns with the MVP spec by using:
- React 18 + TypeScript + Vite for the UI layer
- Pure service functions for tax calculations
- TypeScript models for inputs, outputs, and supported rate values
- CSS Modules and custom properties for scoped styling
- Vitest and React Testing Library for unit and component tests
- Static hosting only for deployment

The feature remains client-only and does not introduce backend, API, database, or state-management dependencies that would violate the MVP constraints.

## Layer Breakdown
- WI-002: Models - define calculator input/output types, supported KiwiSaver rates, and tax constants
- WI-003: Services - implement progressive tax, KiwiSaver, ACC levy, and monthly calculation logic
- WI-004: Styles - implement calculator layout, form styling, result display, and responsive states
- WI-005: Components - build the calculator UI, inputs, validation feedback, and results rendering
- WI-006: Testing - cover service logic, component behavior, edge cases, and accessibility-related scenarios
- WI-007: Documentation - document the calculator purpose, assumptions, usage, and example output
- WI-008: Deployment - prepare the static build and hosting workflow

## Dependency Graph
- WI-002 has no dependencies
- WI-003 depends on WI-002
- WI-004 has no dependencies and can proceed in parallel with WI-002/WI-003
- WI-005 depends on WI-002, WI-003, and WI-004
- WI-006 depends on WI-002, WI-003, and WI-005
- WI-007 depends on WI-005
- WI-008 depends on WI-005 and WI-006

Textual flow:
WI-002 -> WI-003 -> WI-005 -> WI-006 -> WI-008
WI-004 -> WI-005
WI-005 -> WI-007

## Implementation Order
1. WI-002 - Models
2. WI-003 - Services
3. WI-004 - Styles
4. WI-005 - Components
5. WI-006 - Testing
6. WI-007 - Documentation
7. WI-008 - Deployment

## All Requirements
- REQ-001: Provide a calculator that estimates NZ salary/wage deductions from an annual salary and displays a monthly breakdown
- REQ-002: Use IRD-published rates for the 1 April 2025 to 31 March 2026 tax year
- REQ-003: Accept annual salary input and supported KiwiSaver employee contribution rates of 3%, 4%, 6%, 8%, or 10% with 3% as the default
- REQ-004: Calculate annual income tax using the progressive NZ tax brackets defined in the spec
- REQ-005: Calculate annual KiwiSaver employee contribution as annual salary multiplied by the selected rate
- REQ-006: Calculate annual ACC earners' levy at 1.67% with the levy capped at the stated maximum earnings threshold
- REQ-007: Display monthly gross salary, monthly income tax, monthly KiwiSaver, monthly ACC levy, and monthly take-home pay rounded to 2 decimal places
- REQ-008: Constrain the feature to a single main salary/wage income stream and exclude tax-code-specific or pay-period-specific PAYE scenarios

## Acceptance Criteria
- [ ] The calculator can be implemented entirely on the client side using the MVP architecture
- [ ] Every functional requirement from the PAYE spec is traced to at least one layer-specific work item
- [ ] The work item sequence supports a clean dependency order for implementation
- [ ] Negative and boundary scenarios are explicitly planned
- [ ] The feature scope remains limited to the calculator behaviors defined in the spec

