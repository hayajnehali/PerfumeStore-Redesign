# Instructions for Coding Agents

Before doing any work in this repository:

1. Read `AI_RULES.md` completely and follow it as the mandatory project policy.
2. The user requires an explicit approval gate before **every** file change, including small CSS/SCSS, HTML, TypeScript, configuration, formatting, and generated-file changes.
3. First inspect and analyze the relevant code. Then present a precise plan listing every file to be created, modified, deleted, moved, or renamed, the expected result, risks, and verification steps.
4. Stop and wait for the user's explicit approval. Do not edit files, install packages, or run state-changing commands before approval.
5. **This project is strictly UI/UX-only:** make presentation changes only. Do not change DTOs, models, entities, interfaces, contracts, business logic, validation, APIs, services, repositories, database behavior, authentication/authorization, routing, guards, interceptors, CRUD, data flow, or existing functionality.
6. TypeScript edits are allowed only when strictly necessary for presentation-only behavior. Prefer HTML/SCSS; explain why TypeScript is required and preserve all existing behavior and data contracts.
7. If a design request requires a prohibited change, or the boundary is unclear, stop and ask for separate explicit approval. Never silently expand the scope or disable an existing feature to achieve a design.
8. After approval, implement only the approved scope. If additional work becomes necessary, stop and request new approval.
9. Verify the result, inspect the diff, and accurately report what was and was not tested.
10. Work only in this repository. The original `GhorabTech` repository must remain untouched.
11. Communicate in Arabic by default.

Required workflow: **Analyze → Plan → Wait for Approval → Implement → Verify → Report.**

If `AI_RULES.md` is missing or cannot be read, stop and ask the user rather than guessing the rules.
