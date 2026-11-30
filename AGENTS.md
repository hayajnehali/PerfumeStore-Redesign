# Instructions for Coding Agents

Before doing any work in this repository:

1. Read `AI_RULES.md` completely and follow it as the mandatory project policy.
2. For every UI/UX, layout, styling, responsive, typography, visual asset, or component-design task, read `UI_UX_IMPLEMENTATION_PLAN.md`, `UI_UX_PROJECT_REFERENCE.md`, and `AI_RULES.md` completely before analyzing or proposing changes. The implementation plan is the binding record of approved design decisions; the project reference is the technical architecture map. Verify technical details against current source because the code may evolve.
3. The user requires an explicit approval gate before **every** file change, including small CSS/SCSS, HTML, TypeScript, configuration, formatting, and generated-file changes.
4. First inspect and analyze the relevant code. Then present a precise plan listing every file to be created, modified, deleted, moved, or renamed, the expected result, risks, and verification steps.
5. Stop and wait for the user's explicit approval. Do not edit files, install packages, or run state-changing commands before approval.
6. **This project is strictly UI/UX-only:** make presentation changes only. Do not change DTOs, models, entities, interfaces, contracts, business logic, validation, APIs, services, repositories, database behavior, authentication/authorization, routing, guards, interceptors, CRUD, data flow, or existing functionality.
7. TypeScript edits are allowed only when strictly necessary for presentation-only behavior. Prefer HTML/SCSS; explain why TypeScript is required and preserve all existing behavior and data contracts.
8. If a design request requires a prohibited change, or the boundary is unclear, stop and ask for separate explicit approval. Never silently expand the scope or disable an existing feature to achieve a design.
9. After approval, implement only the approved changes. If additional work becomes necessary, stop and request new approval.
10. Verify the result, inspect the diff, and accurately report what was and was not tested.
11. Work only in this repository. The original `GhorabTech` repository must remain untouched.
12. Communicate in Arabic by default.

Required workflow: **Analyze → Plan → Wait for Approval → Implement → Verify → Report.**

If `AI_RULES.md` is missing or cannot be read, stop and ask the user rather than guessing the rules.
If `UI_UX_PROJECT_REFERENCE.md` is missing or cannot be read for a UI/UX task, stop and ask the user rather than assuming the design architecture.
If `UI_UX_IMPLEMENTATION_PLAN.md` is missing or cannot be read for a UI/UX task, stop and ask the user rather than assuming or inventing design decisions.
