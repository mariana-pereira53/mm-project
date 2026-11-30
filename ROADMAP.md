# Clozt - initial roadmap

> **Status:** Proposed sequence for a semester-length project; dates, team capacity, and scope are assumptions. Re-estimate after the first week.

## Milestone 1 - 1-week proof of concept

- Confirm Flutter setup, target platforms, and basic layered app skeleton.
- Demonstrate garment capture/import and local-only photo storage with a small sample wardrobe.
- Fetch and display an Open-Meteo forecast for a selected location.
- Prototype deterministic availability/weather filtering and a backend-proxied recommendation using structured garment attributes.
- Test the photo privacy boundary and record unresolved AI/calendar decisions.

**Exit:** A demonstrable vertical slice works on one target device; no provider secret is shipped in the client; known limitations are recorded.

## Milestone 2 - MVP

- Complete wardrobe add/edit/tag and laundry availability flows.
- Build onboarding, permission explanations, manual fallbacks, and daily recommendation screen.
- Add optional minimal calendar context, outfit locking/regeneration, and weather/dress-code constraints.
- Implement backend proxy safeguards, error handling, privacy-aware logging, and deletion behavior.
- Add focused unit/widget tests and usability-test the main journeys.

**Exit:** Core journeys work end-to-end, Flutter analysis/tests pass, privacy boundaries are verified, and pilot readiness issues are triaged.

## Milestone 3 - External pilot & final release

- Run a small, consented external pilot; measure onboarding completion, recommendation usefulness, repeat use, and reported privacy concerns.
- Fix high-impact reliability/accessibility issues and tune rules based on observed feedback.
- Verify provider terms, privacy notices, data lifecycle, and current Apple/Google store requirements for selected markets.
- Prepare release builds, monitoring/support process, and a rollback plan; submit only after platform review requirements are met.

**Exit:** Pilot findings are addressed or explicitly accepted; release checklist is complete and no unresolved critical privacy/security issue remains.

**Unvalidated assumptions:** Semester duration and staffing, pilot size, target platforms/markets, AI vendor and budget, and store submission lead time.
