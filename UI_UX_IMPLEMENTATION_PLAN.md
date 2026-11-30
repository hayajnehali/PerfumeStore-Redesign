# UI/UX Implementation Plan — PerfumeStore-Redesign

> **Status:** Approved project-wide visual direction and workflow reference.
> **Repository:** `hayajnehali/PerfumeStore-Redesign`
> **Scope:** Storefront and admin UI/UX presentation only. This document does not authorize implementation by itself.

## 1. Design authority and precedence

This document records the user's approved visual direction and durable design decisions.

When working on UI/UX, follow this order:
1. Explicit, current user instructions for the task.
2. `AI_RULES.md` for mandatory repository policy and the UI-only boundary.
3. This document for approved visual direction, design decisions, and design constraints.
4. `AGENTS.md` for the required agent workflow.
5. `UI_UX_PROJECT_REFERENCE.md` for the technical architecture map.
6. Current source code for the actual implementation, bindings, component behavior, and technical facts.

If documents conflict, do not guess or silently reconcile a material conflict. Follow the higher-precedence source and report the inconsistency. The current source is authoritative for what the application currently does; it does not override approved design decisions.

**This document is not blanket permission to redesign pages.** Every task still requires a precise, file-level plan and the user's explicit approval before any file is changed.

## 2. The only approved visual direction

**Modern Minimal** is the single approved direction for this project.

The following directions are not approved and must not be used or mixed into the design:
- Luxury Editorial or classic luxury styling.
- Dark Luxury or dark/gold visual themes.
- Gold as a brand/accent color.
- Ornamental, baroque, glossy, decorative, or unnecessarily elaborate effects.
- Heavy gradients, decorative radial shapes, excessive shadows, or motion added only for visual spectacle.

Do not revive a previous design direction because it appears in old source code, assets, comments, screenshots, or documentation. If the user later wants a different direction, update this document only after a new explicit decision and approved documentation plan.

## 3. Approved color foundation

| Role | Approved value | Usage |
|---|---|---|
| Main surface | `#FFFFFF` | Main page and card backgrounds |
| Alternate surface | `#F7F7F7` | Subtle section/background separation |
| Primary text | `#202020` | Headings and important text |
| Secondary text | `#777777` | Supporting text and metadata |
| Borders/dividers | `#EAEAEA` | Quiet separators and outlines |
| Primary button | `#202020` | Main action surfaces with accessible contrast |

Rules:
- Keep the palette restrained and consistent.
- Do not add gold, brand colors, or new accent colors without user approval.
- Use status colors only where existing functional meaning requires them; do not reinterpret status colors as brand decoration.
- Verify text/background contrast and interactive states.
- Existing SCSS variables may be legacy values. Their presence is not approval to use them in new storefront styling.

## 4. Approved visual principles

- Clear hierarchy: users should immediately understand the page title, primary content, and next action.
- Simple geometry: clean sections, restrained borders, and consistent corner treatment.
- Purposeful whitespace: enough separation to improve scanning, without wasting space.
- Restrained typography: readable sizes, weights, and line heights; no decorative font changes without approval.
- Product-first imagery: product images must remain clear and must use existing live data/assets unless new assets are separately approved.
- Consistency: repeated components should share spacing, alignment, card structure, and interaction states.
- Minimal motion: motion must be subtle, purposeful, performant, and respect `prefers-reduced-motion`.
- Accessibility: semantic markup, keyboard access, focus visibility, readable contrast, labels, and touch-friendly targets.

## 5. Approved storefront homepage composition

The currently approved homepage structure retains:
1. Hero/slider.
2. Product collections.
3. Inquiries/contact section.
4. Reviews section.
5. Simple footer.

Visual expectations:
- **Header:** clean white header, simple navigation, clear spacing, restrained separators, and no ornamental decoration.
- **Hero:** clear existing perfume/product image, concise copy, strong readable hierarchy, and simple controls. Do not obscure the image with unnecessary shapes or effects.
- **Product collections:** consistent product cards, clear imagery, readable names/prices, and a responsive grid.
- **Categories:** simple category presentation and consistent imagery if/when a category section is separately approved for activation or redesign.
- **Inquiries:** retain existing inquiry/contact information and functional links; present it clearly with restrained spacing.
- **Reviews:** retain existing review content and data; use simple readable review presentation.
- **Footer:** simple layout, clear links, language controls, and existing payment information.

The category and About sections are commented out in the inspected homepage template. Do not activate, remove, or rearrange them as part of unrelated work. Any change to homepage composition needs its own explicit plan and approval.

## 6. Responsive and language requirements

- Support desktop, tablet, and mobile.
- Test Arabic RTL and English LTR.
- Prefer logical CSS properties such as `margin-inline`, `padding-inline`, and `inset-inline`.
- Avoid hard-coded left/right assumptions unless the actual component requires them.
- Check text wrapping, navigation, slider controls, product grids, cards, footer, and touch targets at relevant widths.
- Preserve existing language switching and translation data.

## 7. Decisions that remain open

Do not invent or silently finalize any of the following:
- Store/brand name and brand messaging.
- Final logo and logo treatment.
- Font pairing or external font loading.
- Photography/art direction and any new imagery.
- Detailed page-specific compositions outside the approved homepage structure.
- New accent colors, gradients, shadows, radii, or motion systems beyond the principles above.
- Any redesign or activation of admin pages, category/About sections, or other routes.

When one of these decisions is required, present a small set of clear options and ask the user before implementation.

## 8. UI-only implementation boundary

Every design change must remain presentation-only.

Allowed after explicit approval:
- HTML/semantic markup used only to present existing information and functionality.
- SCSS/CSS, layout, spacing, typography, colors, borders, visual states, and non-functional decorative animation.
- Presentation-only assets explicitly approved by the user.
- TypeScript only when strictly necessary for presentation-only behavior, with a clear explanation why HTML/SCSS cannot achieve the result and separate approval if outside the task's approved file list.

Never change as part of a design task:
- DTOs, models, entities, interfaces, enums, API contracts, endpoints, payloads, services, repositories, database access, or persistence.
- Business logic, calculations, validation, data transformations, or data ownership.
- Authentication, authorization, permissions, tokens, sessions, guards, routes, redirects, or navigation behavior.
- Existing data bindings, service calls, event meanings, control flow, or functional controls.
- Existing user workflows, including search, sorting, filters, pagination, product variants, cart, checkout/payment, dialogs, forms, upload, and account actions.

Never replace live data with mock or hard-coded content. Never hide, remove, or disable a feature to simplify the design. If a requirement conflicts with this boundary, stop and request a separate decision.

## 9. Component design standards

These are presentation principles, not permission to modify every component at once.

| Component/area | Standard |
|---|---|
| Header | White, clean, compact, clear alignment, simple separators |
| Navbar | Simple text hierarchy, clear active/hover/focus states, uncluttered dropdowns |
| Hero/slider | Clear image, concise text, readable overlay only when needed, minimal controls |
| Product cards | Consistent image area, aligned names/prices, restrained border/shadow, clear click affordance |
| Collections | Clear section heading, consistent grid/gaps, responsive columns |
| Categories | Simple consistent image tiles; only when the section is approved for use |
| Inquiries | Clear contact methods and existing links, minimal visual noise |
| Reviews | Readable content, consistent card spacing, restrained separators |
| Footer | Simple information hierarchy, readable links, clear language/payment areas |
| Admin | Clean, functional, data-dense presentation; preserve Material/Bootstrap controls and all admin workflows |

For every specific task, inspect the exact templates, styles, shared usages, and responsive behavior before proposing file changes.

## 10. Mandatory workflow for every AI agent

### Before analysis
- Read `AI_RULES.md`, `AGENTS.md`, `UI_UX_IMPLEMENTATION_PLAN.md`, and `UI_UX_PROJECT_REFERENCE.md` completely.
- Confirm the repository is `PerfumeStore-Redesign`; never modify the original `GhorabTech` repository.
- Inspect the current branch and relevant source files.
- Verify the reference documentation against current code.
- Identify functional bindings, inputs/outputs, events, routes, service calls, and states that must remain unchanged.
- Separate verified facts, assumptions, and decisions that need user input.

### Before implementation
- Present a precise plan with every file to be created, modified, deleted, moved, or renamed.
- Explain the exact change per file, expected result, side effects, risks, and verification.
- Wait for explicit approval of that exact plan.
- Approval for one task or one file does not authorize additional changes.
- If new scope is needed, stop and request approval.

### After approval
- Implement only the approved file list and scope.
- Do not add dependencies, change architecture, or refactor unrelated code.
- Inspect the full diff and confirm that only approved presentation changes were made.
- Run available build/tests/lint checks when authorized and possible.
- Verify desktop/tablet/mobile and RTL/LTR as relevant.
- Report exact files, checks and results, limitations, and outstanding visual QA.
- Do not commit, push, create/merge PRs, or deploy unless the user explicitly authorizes that exact repository action.

## 11. Review checklist

- [ ] The design follows Modern Minimal only.
- [ ] No gold, dark-luxury, ornamental, glossy, or unnecessary decorative styling was introduced.
- [ ] The approved palette is used consistently.
- [ ] Existing content and live data remain intact.
- [ ] All functional controls and workflows are preserved.
- [ ] No prohibited API, model, service, route, auth, or business logic files changed.
- [ ] Arabic RTL and English LTR are checked.
- [ ] Desktop, tablet, and mobile layouts are checked.
- [ ] Keyboard focus, contrast, labels, and reduced-motion behavior are considered.
- [ ] The complete diff contains only the approved files and changes.
- [ ] Build/tests/lint outcomes are reported accurately.
- [ ] Any unverified visual behavior is explicitly identified as pending.

## 12. Change history

- **Modern Minimal approved:** white `#FFFFFF`, light gray `#F7F7F7`, primary text `#202020`, secondary text `#777777`, borders `#EAEAEA`, and dark primary buttons `#202020`.
- **Homepage composition approved:** hero, product collections, inquiries, reviews, and simple footer.
- This document is the durable record of those decisions. Do not alter approved decisions without the user's explicit direction and a documented approval.
