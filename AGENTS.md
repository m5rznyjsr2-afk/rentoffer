# RentOffer — Engineering instructions

## Source of truth
- The current application is the repository's index.html. The six-page brochure source is a separate deliverable and must never overwrite the application.
- Read current main and existing issues before changes; keep existing updates. Do not commit secrets, real user data, card numbers, or contracts to this public repo.
- Maintain approved RentOffer identity, RTL Arabic, readable light-first interface, and approved terms.
- Do not change business rules, commission, time limits, cancellation, rewards, or pricing without explicit founder approval. Office confirmation must precede payment; office quotes are sealed from competitors.
- Demo data, local persistence, payment simulation and local rule-based assistant must be accurately labeled. Never collect actual payment details in demo; licence image reading is not authentication.

## Delivery gates
1. Work on a scoped feature or fix branch, never directly on main. Start from the latest main.
2. Explain the problem, affected files, scope and acceptance criteria in the linked issue.
3. Preserve behavior outside scope; review diff and parse all JavaScript.
4. Test with synthetic data in a clean browser: welcome -> demo customer -> request -> offers -> selection -> office confirms -> simulated payment -> booking; test declined payment, cancellation and narrow viewport. Check browser console and dark mode. Test owner/employee permissions on real backend when available.
5. Document actually executed tests and untested items separately; do not claim success without evidence. Attach screenshots where possible.
6. Open a PR for review. Merge only after required tests and founder approval of policy/design changes.
7. Do not use the prototype for real customer records or payments; production requires secure backend, server-side authorization, payments and compliance review.

## Roles
See AI-TEAM.md. Rakan and Maha coordinate; Faisal/Badr own code; Noura/Leen own design; Haya reviews tests; Sami/Majed review security and risk. These are virtual roles, not independent GitHub users.
