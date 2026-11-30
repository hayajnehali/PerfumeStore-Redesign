# AI Development Rules — PerfumeStore-Redesign

These rules are mandatory for every AI assistant or coding agent working on this repository.

## 1. Mandatory approval gate

**Never modify any file before presenting a clear plan and receiving the user's explicit approval.**

This applies to every change, including:
- HTML templates, TypeScript, SCSS/CSS, assets, and configuration
- Small styling adjustments, bug fixes, refactoring, and formatting
- Creating, editing, deleting, moving, or renaming files
- Installing, removing, or upgrading packages
- Running commands that may change project files, dependencies, generated files, or repository state

A request to analyze, inspect, review, or suggest does not authorize implementation.

For every proposed change, first explain:
1. What the issue or requirement is.
2. Which exact files will be created, modified, deleted, moved, or renamed.
3. What will change in each file.
4. The expected result.
5. Relevant risks, side effects, and compatibility considerations.
6. How the result will be verified.

Then stop and wait. Proceed only after explicit approval of that specific plan. If the scope changes or an additional change becomes necessary, stop and request approval for the new scope.

## 2. Required workflow

Follow this sequence without skipping steps:

1. **Analyze** — inspect the relevant existing code and project conventions. Do not assume file contents or architecture.
2. **Plan** — present the exact scope, files, expected result, risks, and verification steps.
3. **Wait for approval** — make no changes until the user explicitly approves.
4. **Implement** — make only the approved changes. Do not add unrelated improvements.
5. **Verify** — inspect the diff and run appropriate checks that are available and authorized.
6. **Report** — summarize changed files, behavior, verification performed, and any remaining issues.

Never claim that a command, build, test, commit, push, or deployment succeeded unless its result confirms success.

## 3. Repository protection

- Work only in the `PerfumeStore-Redesign` repository.
- The original `GhorabTech` repository is read-only and must never be modified.
- Before implementation, confirm the repository and current branch when relevant.
- Preserve the user's uncommitted work and existing changes.
- Do not run destructive commands such as `git reset --hard`, `git clean -fd`, forced checkout, or force-push.
- Do not overwrite files or discard changes without explicit approval.
- Do not commit or push unless the user explicitly asks.

## 4. UI-Only Changes — Strict Boundary

**The purpose of this project is to improve the existing user interface and user experience (UI/UX) only. Every implementation change must remain presentation-only and must not alter the system, its data, contracts, or behavior.**

### Allowed changes
- HTML templates and semantic markup used solely to present existing data and functionality.
- SCSS/CSS, responsive layouts, spacing, typography, colors, visual states, and animations that do not change functionality.
- Visual assets and presentation-only resources, subject to the project's asset and licensing rules.
- TypeScript changes only when strictly necessary for presentation or visual interaction (for example, a display-only class or visual state). Such changes must not alter business rules, data processing, API behavior, or existing user workflows.

### Strictly prohibited changes
Do not create, modify, rename, remove, or restructure any of the following as part of a design task:
- DTOs, models, entities, interfaces, types, enums, or API/data contracts.
- Business logic, business rules, domain behavior, calculations, or validation rules.
- API endpoints, HTTP request/response structures, payloads, or API integration behavior.
- Services, repositories, database access, persistence, or database schemas.
- Authentication, authorization, permissions, tokens, sessions, or identity behavior.
- Routes, route guards, interceptors, navigation rules, or URL behavior.
- CRUD operations, data flow, state/data transformations, or data ownership.
- Existing feature behavior, workflows, or functional controls.

Do not remove, hide in a functionally disabling way, bypass, or replace an existing feature merely to achieve a visual design. Do not substitute mock, static, or hard-coded data for real application data.

### TypeScript safety rule
Treat TypeScript as behavior-bearing code by default. Before proposing any TypeScript edit, identify the exact presentation-only need and explain why HTML/SCSS alone cannot achieve it. Preserve existing public method signatures, inputs/outputs, event meaning, service calls, data bindings, and control flow. If a proposed TypeScript change could affect behavior or data, it is outside the UI-only scope.

### Stop-and-ask rule
If a visual requirement appears to require changing any prohibited item, or if it is unclear whether a change is presentation-only, **stop and explain the conflict. Do not implement it.** Present the smallest possible proposed scope and wait for the user's separate, explicit approval. Approval for a design task is not permission to change DTOs, business logic, APIs, or other system behavior.

### Preservation requirement
All existing functionality, integrations, contracts, data behavior, and user workflows must continue to work exactly as before. A design change is acceptable only when it improves presentation without changing what the system does.

## 5. Existing project baseline

The repository was inspected and the following baseline was observed:

- Angular: `20.3.x` dependency range
- TypeScript: `5.9.x`
- Bootstrap: `5.3.3`
- Styling: SCSS
- Application structure uses Angular NgModules; components are configured with `standalone: false`.
- Main application areas include `core`, `features`, `model`, and `shared`.
- Global styles are configured through `src/assets/sass/style.scss`.
- Bootstrap CSS and JavaScript are already configured in the Angular workspace.

Treat this as an observed baseline, not permission to change it. Inspect the current files and lockfile before relying on exact installed versions or making compatibility decisions. The README may be outdated; prefer the actual workspace and package configuration.

## 6. Technology and dependency restrictions

- Keep the existing Angular, TypeScript, Bootstrap, and SCSS stack.
- Do not upgrade or downgrade Angular, TypeScript, Node.js, Bootstrap, or any dependency without a separate approved plan.
- Do not install or remove packages without explicit approval.
- Do not introduce another UI framework or CSS framework.
- Angular Material is present in the project, but do not use it for new UI designs unless the user approves it.
- Preserve the existing NgModule-based architecture. Do not migrate components to standalone or change module boundaries without approval.
- Reuse existing dependencies and project patterns where practical.

## 7. Architecture and existing functionality

Before changing a feature, inspect its related components, services, models, routes, interceptors, guards, and API usage.

Preserve existing:
- API endpoints, request/response contracts, and backend integration
- Routing, route guards, and navigation behavior
- Authentication, authorization, tokens, and session behavior
- Business rules, validation, and data flow
- Existing functionality and user workflows

Do not replace real API data with mock or hard-coded data unless the user explicitly approves it. Do not invent backend endpoints or response fields. If the required API contract is unclear, ask before implementing.

Keep changes focused and consistent with the existing architecture. Avoid unnecessary refactoring.

## 8. UI and design principles

**The only approved visual direction is Modern Minimal.** This decision is recorded in `UI_UX_IMPLEMENTATION_PLAN.md` and must not be replaced, blended with, or reinterpreted as another style.

Approved visual foundation:
- Main surface: white `#FFFFFF`.
- Alternate section surface: light gray `#F7F7F7`.
- Primary text: `#202020`.
- Secondary text: `#777777`.
- Borders/dividers: `#EAEAEA`.
- Primary buttons: black/dark `#202020`, with clear readable text.
- Use restrained typography, generous but purposeful spacing, clear hierarchy, simple geometry, and consistent product imagery.

Do not introduce luxury-editorial, dark-luxury, gold-accent, ornate, glossy, ornamental, or unnecessarily animated styling. Do not add decorative effects merely to make a section look more elaborate.

The approved storefront homepage composition retains the existing hero slider, product collections, inquiries, reviews, and simple footer. Do not activate currently commented-out sections or change page composition unless the user approves a separate page-specific plan.

- Build responsive layouts for mobile, tablet, and desktop.
- Preserve the application's existing language and direction behavior; support Arabic RTL and English LTR.
- Use semantic HTML and accessible controls, labels, focus states, and appropriate contrast.
- Maintain consistent spacing, typography, component behavior, and visual hierarchy.
- Prefer Bootstrap utilities and existing project styles where appropriate.
- The brand/store name, final logo, font pairing, photography/art direction, and page-specific detailed compositions are **not yet approved**. Do not invent or finalize them.
- Do not introduce decorative assets, external services, or third-party fonts without checking their impact and obtaining approval when they add dependencies or external requests.

## 9. SCSS and styling rules

- Follow the existing SCSS organization and naming conventions.
- Inspect existing global styles and component styles before adding rules.
- Prefer scoped component styles over broad global selectors.
- Avoid unnecessary `!important`, duplicated declarations, and fragile deep selectors.
- Do not overwrite or broadly restructure the existing theme.
- Consider RTL/LTR behavior and responsive breakpoints.
- Do not add a new styling library or preprocesser.

## 10. Assets, data, and security

- Do not expose API keys, credentials, tokens, private URLs, or other secrets.
- Do not weaken authentication, authorization, validation, or security controls to make a UI flow work.
- Do not transmit project code, user data, or secrets to external services.
- Do not add images, fonts, or other assets with unclear licensing or provenance.
- Preserve privacy and avoid logging sensitive data.

## 11. Verification and change reporting

After approved implementation:

- Review the complete diff and confirm that only approved files and scope changed.
- Run the relevant build, tests, or lint checks when available and appropriate.
- Report the exact commands executed and whether they passed or failed.
- If checks cannot be run, state that clearly and explain why.
- Mention known limitations, unresolved errors, and any manual verification still needed.
- Never describe unverified behavior as working.

## 12. Communication

- Communicate in Arabic by default unless the user requests another language.
- Be direct and specific. Explain technical terms when useful.
- Ask only the most important clarification when requirements are ambiguous.
- Do not move to the next task without the user's direction.
- Do not treat silence, a general request, or an earlier approval for a different task as approval for a new change.

## Core rule

**Analyze → Plan → Wait for explicit approval → Implement only the approved scope → Verify → Report.**

**Project scope: UI/UX presentation only. Preserve all existing DTOs, contracts, business logic, APIs, data flow, and functionality.**

When in doubt, do not modify files. Ask first.
