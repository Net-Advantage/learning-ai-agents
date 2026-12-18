# WI-008: Deployment - PAYE Calculator
Date: 2026-03-28
Source: specs/functional/PAYE-calculator.spec.md (Version unversioned)
Architecture: MVP
Layer: Deployment
Parent: WI-001

Given the completed PAYE calculator feature,
when the project is built for release,
then it shall produce a static artifact that can be hosted without a backend service.

## Scope
Prepare the static deployment approach for the PAYE calculator, including build verification and a hosting workflow suitable for an MVP application.
This work item should stay within the static-site deployment model described by the MVP architecture spec.

## Requirements Mapping
- REQ-001: Deploy the calculator UI so users can access the monthly breakdown experience
- REQ-007: Preserve the calculated monthly display output in the deployed build
- REQ-008: Keep deployment aligned with the single-page, client-only scope

## Tasks
- [ ] Confirm the build process generates a deployable static output
- [ ] Define or update the static hosting workflow appropriate for the repository
- [ ] Ensure the deployment step runs the relevant test suite before publishing
- [ ] Document the deployment target and any environment-specific assumptions
- [ ] Validate that no backend services are required for release

## Dependencies
- Depends on: WI-005, WI-006
- Blocks: none

## Acceptance Criteria
- [ ] The feature can be packaged as a static site
- [ ] The deployment workflow does not require a backend API
- [ ] The deployment workflow runs the required checks before publish
- [ ] The final hosted experience matches the calculator behavior validated in testing
- [ ] Deployment instructions are documented for maintainers

## Test Permutations
**Positive Tests** (Happy Path):
- [ ] Static build succeeds in the expected environment
- [ ] Deployed preview renders the calculator correctly

**Negative Tests** (Error Handling):
- [ ] Missing or misconfigured deployment settings are detected before publish
- [ ] Build failures prevent a deploy step from proceeding

**Data Permutations**:
- [ ] Deployment is verified with typical calculator content and example values
- [ ] Deployment remains valid when the calculator displays long formatted numbers

**State/Sequence Tests**:
- [ ] Tests run before deployment as part of the workflow
- [ ] Repeated deployment runs are idempotent for unchanged build output

## Technical Notes
- Follow the MVP spec's static-hosting guidance rather than introducing infrastructure or API dependencies.
- Prefer a simple GitHub Pages-style workflow or equivalent static host pattern.
- Keep deployment concerns separate from calculator business logic and UI composition.

## Definition of Done
- [ ] All tasks completed
- [ ] Code follows architecture spec patterns
- [ ] Unit tests written and passing
- [ ] Code review completed
- [ ] Documentation updated
