# WI-004: Styles - PAYE Calculator
Date: 2026-03-28
Source: specs/functional/PAYE-calculator.spec.md (Version unversioned)
Architecture: MVP
Layer: Styles
Parent: WI-001

Given the PAYE calculator interface,
when the UI renders on different screen sizes and interaction states,
then the styling shall present a clear, accessible, and responsive calculator layout.

## Scope
Create the CSS architecture for the calculator shell, form controls, results panel, spacing, visual hierarchy, and state styles such as focus, invalid, and disabled states.
This work item covers presentation only and must not contain business logic.

## Requirements Mapping
- REQ-001: Support a readable monthly breakdown presentation
- REQ-003: Support visible styling for the salary input and KiwiSaver rate selection
- REQ-007: Present monthly output values clearly and consistently
- REQ-008: Keep the UI focused on the single calculator scenario in the spec

## Tasks
- [ ] Define the calculator layout and spacing rules using CSS custom properties
- [ ] Style the annual salary input, KiwiSaver selector, and action controls
- [ ] Style the results summary and monthly breakdown sections
- [ ] Add responsive styles for narrow and wide viewports
- [ ] Add focus, invalid, disabled, and success-state styling
- [ ] Ensure the visual treatment does not rely on any forbidden CSS framework

## Dependencies
- Depends on: none
- Blocks: WI-005

## Acceptance Criteria
- [ ] The calculator remains readable on mobile and desktop viewports
- [ ] Input, error, and result states are visually distinguishable
- [ ] Focus indicators are visible for keyboard users
- [ ] Styling follows the MVP CSS constraints and uses scoped/component-friendly patterns
- [ ] Styling does not require backend-driven theming or runtime style injection

## Test Permutations
**Positive Tests** (Happy Path):
- [ ] Layout renders correctly with typical content length
- [ ] Results panel remains readable when all monthly values are populated

**Negative Tests** (Error Handling):
- [ ] Invalid input state remains visually obvious
- [ ] Disabled controls remain clearly disabled

**Data Permutations**:
- [ ] Layout handles short, long, and formatted currency values
- [ ] Layout handles compact and expanded viewport widths

**State/Sequence Tests**:
- [ ] Focus styles appear in tab order across inputs and controls
- [ ] Error styling appears and disappears when validation state changes

## Technical Notes
- Use CSS Modules or similarly scoped styles for component-specific styling.
- Prefer CSS custom properties for spacing, color, and typography tokens.
- Keep the visual language simple enough to support later migration to a full architecture if needed.

## Definition of Done
- [ ] All tasks completed
- [ ] Code follows architecture spec patterns
- [ ] Unit tests written and passing
- [ ] Code review completed
- [ ] Documentation updated

