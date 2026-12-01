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
- Additional font families or external font requests beyond the approved typography pairing.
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
- Follow the user's standing instruction to prepare a PR after each approved implementation phase; this authorizes the necessary branch/commit/push/PR preparation. It does not authorize merge. Merge requires separate explicit user approval; deployment also requires explicit authorization.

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


---

## 13. Approved homepage improvement roadmap

> **Approval status:** The user approved this roadmap and its execution method on 2026-12-01.
> **Target:** Existing storefront homepage only.
> **Design direction:** Modern Minimal, as defined above.
> **Execution mode:** All listed phases are approved as the overall roadmap, but they must be executed sequentially with a user review and acceptance gate after every phase.
> **Important:** This roadmap records scope and acceptance criteria. It is not permission to begin every phase automatically or to edit all listed files at once.

### 13.1 Binding user decisions

The following decisions are approved and must not be re-opened without a new user request:

1. **Product collection layout:** use a flexible, visually balanced responsive product grid. Do not force a fixed four-column layout at every desktop width.
2. **Execution approach:** prepare the full roadmap, then implement one phase at a time. After each phase, inspect and verify the result, present it to the user, and wait for explicit acceptance before starting the next phase.
3. **Design system:** retain the Modern Minimal direction and the approved palette in Sections 2–3.
4. **Functional preservation:** preserve live data, product ordering/business behavior, existing interactions, links, and application workflows.
5. **No silent scope expansion:** if a phase requires files or changes outside its approved file-level plan, stop and request separate approval.

### 13.2 Roadmap scope and phase order

The overall roadmap contains six phases, in this exact order:

#### Phase 1 — Header and Navbar

Initial candidate files (must be re-verified against current source before the phase plan is presented):
- `src/app/features/user/layout/user-layout/user-layout.component.scss`
- `src/app/shared/component/navbar/navbar.component.scss`
- `src/app/shared/component/top-header/top-bar.component.scss`

Goals:
- Correct unintended navigation wrapping, including a single category appearing alone on a second row where this is caused by spacing or flex sizing.
- Balance category spacing and typography against the available container width.
- Review total header height and the alignment of logo, search, language, and cart areas.
- Preserve all current navigation items, links, menu behavior, search, cart, language switching, and the existing mobile navigation behavior.
- Do not hide categories or alter route/navigation behavior to make the layout fit.

Acceptance criteria:
- Desktop navigation is visually balanced and does not create an unintended isolated second row.
- Header regions align consistently and do not consume excessive vertical space.
- No item or functional control is lost.
- Tablet/mobile behavior remains usable and is checked in both Arabic RTL and English LTR.

#### Phase 2 — Hero Slider

Initial candidate file:
- `src/app/features/user/layout/slider-home/slider-home.component.scss`

Goals:
- Improve balance between the existing hero image and text content.
- Refine content positioning, sizing, spacing, and readability.
- Verify image sizing and cropping so the product/perfume subject is not unintentionally cut off or distorted.
- Refine existing slider controls and indicators without changing slide data or slider behavior.

Acceptance criteria:
- Image and copy have a clear visual hierarchy at desktop, tablet, and mobile widths.
- Existing images remain intact and display without distortion or unintended cropping.
- Existing slide navigation and interactions continue to work.
- Text remains readable in RTL and LTR.

#### Phase 3 — Product Collections and Cards

Initial candidate file:
- `src/app/features/user/user-shared-section/product-collection-section/product-collection-section.component.scss`

Goals:
- Implement a flexible grid that responds to available width and actual item count.
- Review layouts containing 5, 6, 7, and 8 products, including incomplete final rows.
- Keep card widths and spacing visually balanced; do not stretch a lone final card unnaturally or leave avoidable large gaps.
- Standardize image-area proportions, card alignment, product-name readability, and price placement.
- Inspect image behavior per the actual product assets; do not apply `object-fit: cover` indiscriminately where showing the entire product image is important.
- Review vertical spacing between collection sections and avoid double spacing from component styles plus Bootstrap utilities.

Acceptance criteria:
- Grid columns adapt to available width rather than remaining fixed at four for every desktop size.
- Tested item counts produce balanced rows and consistent card dimensions.
- Product images are not distorted or unintentionally cropped.
- Names and prices remain readable and aligned.
- Existing product data, ordering, click targets, and interactions remain unchanged.

#### Phase 4 — Inquiries and Reviews

Initial candidate files:
- `src/app/features/user/user-shared-section/inquiries-section/inquiries-section.component.scss`
- `src/app/features/user/user-shared-section/reviews-section/reviews-section.component.scss`

Goals:
- Organize existing contact methods, icons, headings, and supporting copy.
- Improve the visual separation and hierarchy of contact/offer content without inventing new content.
- Balance existing review sources and improve spacing around review content.
- Present existing delivery information clearly.
- Preserve all existing contact details, review data, external links, and interactions.

Acceptance criteria:
- Contact methods are easy to scan and visually consistent.
- Review content and delivery information have clear hierarchy.
- No contact value, review, link, or existing behavior is changed or removed.
- Layout remains readable in desktop/tablet/mobile and RTL/LTR.

#### Phase 5 — Footer

Initial candidate file:
- `src/app/shared/component/footer/footer.component.scss`

Goals:
- Improve grouping and alignment of existing footer links and information.
- Refine language, payment, and copyright areas.
- Use consistent spacing and readable typography.
- Preserve existing links, language controls, payment information, and behavior.

Acceptance criteria:
- Footer information has a clear hierarchy and consistent alignment.
- All existing links and controls remain available and functional.
- Footer remains usable at all supported widths and in both directions.

#### Phase 6 — Full-page verification

This phase is a verification phase, not pre-approved permission for additional code changes.

Verification matrix:
- Desktop at more than one viewport width.
- Tablet and mobile.
- Arabic RTL and English LTR.
- Header/navigation wrapping and controls.
- Hero image sizing, cropping, and slide interactions.
- Product grids with 5, 6, 7, and 8 items where the live page or safe test setup permits.
- Product image integrity, names, prices, and card alignment.
- Inquiries, reviews, footer, links, and interactive controls.
- Horizontal overflow, text clipping, spacing consistency, and touch target usability.
- Angular build and applicable project checks, where the environment and permissions permit.
- Final diff review against the approved file lists.

Any issue discovered that requires code changes beyond the approved phase scope must be documented and presented as a separate plan for approval. Do not silently include fixes in Phase 6.

### 13.3 Mandatory phase gate

For **each** phase, every AI agent must follow this exact sequence:

1. Read the required project documents completely: `AI_RULES.md`, `AGENTS.md`, `UI_UX_IMPLEMENTATION_PLAN.md`, and `UI_UX_PROJECT_REFERENCE.md`.
2. Inspect the current branch, current source, exact templates/styles, shared usages, responsive rules, and relevant global styles.
3. Verify the candidate file list. The candidate list above is not final authorization; report any difference found.
4. Present a phase-specific plan that names every file to be created, modified, deleted, moved, or renamed.
5. For each file, explain the intended change, expected visual result, risks, dependencies, and verification method.
6. Wait for the user's explicit approval of that exact phase plan. Roadmap approval does not replace phase-level approval.
7. Implement only the approved files and changes for that phase.
8. Inspect the complete diff and verify that no unrelated or prohibited changes occurred.
9. Run available checks and perform visual verification where possible. Clearly distinguish verified results from assumptions or checks that could not be run.
10. Present screenshots/results, exact changed files, test/build outcomes, and remaining limitations to the user.
11. Stop. Do not start the next phase until the user explicitly accepts the current phase result.

If the user requests changes to the current phase after review, prepare a precise follow-up plan and obtain approval before editing. Do not treat feedback as automatic authorization to make edits.

### 13.4 Global implementation constraints for this roadmap

- **The goal is a complete Modern Minimal visual redesign of the approved storefront homepage, not a sequence of SCSS-only overrides.** Evaluate each component's rendered structure, hierarchy, semantic markup, imagery, layout, responsive behavior, and styling as one coherent design.
- Presentation-only **HTML and SCSS/CSS changes are both allowed in principle** when they are necessary to achieve the approved Modern Minimal design. This is an approved expansion of the earlier SCSS-only candidate scope; it does not authorize editing every template or changing any file without a phase-specific approval.
- Before each phase, re-inspect the current source and identify the exact HTML templates and SCSS files required. The candidate file paths in Sections 13.2 and 13.5 are starting points, not a fixed or exhaustive allowlist. The exact file-level plan for that phase must name every file to be changed.
- Prefer component-scoped HTML/SCSS. A global SCSS partial or shared component may affect other storefront routes or the admin experience; inspect all usages and request separate approval if the impact cannot be contained within the approved phase.
- TypeScript is **not included** in the general HTML/SCSS approval. If presentation-only behavior cannot be achieved safely through HTML/SCSS, stop, explain why, name the exact TypeScript file and behavior, and obtain separate explicit approval.
- No API, DTO, model, interface, service, repository, route, guard, authentication, data, business-logic, validation, dependency, or other behavior-bearing changes are permitted.
- Preserve live data, bindings, event meanings, links, navigation behavior, product ordering, and all existing workflows. Semantic HTML improvements must retain the same actions and destinations.
- Do not introduce mock data, hard-coded product content, replacement images, new fonts, new dependencies, or new brand colors.
- Do not activate commented-out homepage sections, change section order, or change homepage composition.
- The approved palette and Modern Minimal principles remain binding. Do not introduce Luxury Editorial, Dark Luxury, gold accents, decorative ornaments, or effects that conflict with Sections 2–4.
- Keep the original `GhorabTech` repository untouched.
- The user has a standing instruction to prepare a PR after each approved implementation phase. Prepare the branch, commit, push, and PR after the approved phase implementation; present it for review. **This does not authorize merging.** Merge only after a separate explicit user instruction. Do not deploy without explicit authorization.

### 13.5 Phase status tracking

Update this table only when the corresponding work has actually occurred and is supported by verifiable evidence. Distinguish a merged styling-only implementation from completion and acceptance of the full visual redesign.

| Phase | Scope | Status |
|---|---|---|
| 1 | Header and Navbar | Partially implemented — PR #6 merged (SCSS-only); comprehensive Modern Minimal redesign and visual acceptance remain pending |
| 2 | Hero Slider | Partially implemented — PR #8 merged (SCSS-only); comprehensive Modern Minimal redesign and visual acceptance remain pending |
| 3 | Product Collections and Cards | Partially implemented — PR #9 merged (SCSS-only); comprehensive Modern Minimal redesign and visual acceptance remain pending |
| 4 | Inquiries and Reviews | Not started |
| 5 | Footer | Not started — existing styling was previously judged broadly compatible, but this phase still requires source review and formal acceptance |
| 6 | Full-page verification | Not started |

**Verified implementation history (do not confuse this with full redesign completion):**
- The earlier foundational Modern Minimal styling was merged through PR #4. It changed eight SCSS files and did not constitute completion of the full homepage redesign.
- PR #6 merged Phase 1's initial SCSS-only header/navbar adjustments. The Angular Build Check passed in GitHub Actions; browser-based visual QA was not performed.
- PR #8 merged Phase 2's initial SCSS-only hero adjustments. A successful build or browser visual QA was not established for that PR.
- PR #9 merged Phase 3's initial SCSS-only product collection/card adjustments. A successful build or browser visual QA was not established for that PR.
- PR #5 updated project design documentation and the implementation roadmap; it did not implement the remaining homepage redesign phases.
- These merged changes remain part of the current baseline. Future phases must inspect and improve the actual current result rather than blindly reapply or duplicate previous changes.

**Current project state:** The only approved visual direction remains Modern Minimal. The initial SCSS styling passes for Phases 1–3 are merged, but they must not be represented as proof that the complete design has been achieved. The next work is a component-by-component redesign review, starting with Phase 1, with HTML/SCSS file scope identified and approved before implementation. Phases 4–6 remain pending.

---

## 14. Authoritative clarification — full Modern Minimal redesign

This section is the current authoritative clarification for the scope and status of the homepage redesign. If older wording elsewhere in this document describes the roadmap as SCSS-only, or labels the first three merged styling passes as completed phases, this section and the updated Section 13.4–13.5 supersede that wording.

### 14.1 What the approved goal means

The goal is to make the **existing storefront homepage feel like one coherent Modern Minimal design**, not merely to recolor existing elements or add CSS overrides.

Review the whole visual experience and consistency of:
- Store header and category navigation.
- Hero slider and its image/text composition.
- Product collection headings, cards, imagery, prices, and responsive grid.
- Inquiries/contact section.
- Reviews section.
- Footer.

The approved visual direction and palette remain exactly those in Sections 2–4. Do not blend in Luxury Editorial, Dark Luxury, gold accents, ornate decoration, or unrelated visual styles.

This is a redesign of presentation and composition within the existing approved homepage. It is **not** permission to change the homepage's section order, activate commented-out sections, add new content, invent brand assets, or redesign unrelated routes.

### 14.2 HTML and SCSS are both valid presentation tools

The user has explicitly approved considering HTML template changes when required to achieve the intended presentation.

Allowed after phase-specific approval:
- HTML changes that improve semantic structure, visual grouping, accessible markup, and presentation of existing content and controls.
- SCSS/CSS changes for layout, responsive behavior, typography, color, spacing, borders, image presentation, and visual states.
- Global SCSS changes only when a verified global rule must be corrected and all affected usages are understood.

Do not keep adding component-level overrides to compensate for an unsuitable template structure or conflicting global rules when a small, safe HTML or scoped-style correction is the better solution.

Still prohibited:
- Changing TypeScript, service calls, models, DTOs, API contracts, business logic, validation, routing, guards, authentication, data bindings, event meanings, or functional workflows.
- Removing or disabling controls, changing destinations, changing product ordering, or replacing live content with mock content.
- Adding dependencies, external fonts, new imagery, or new brand colors without separate approval.

Any TypeScript requirement must be raised as a separate proposal with the exact file, reason, and proof that HTML/SCSS cannot meet the presentation need.

### 14.3 Audit findings to re-check against source before implementation

The following are review observations from the latest homepage audit. They are not automatic authorization to change files; verify them again against the current branch and exact source before including them in a phase plan.

**Header and Navbar**
- Re-check header composition and alignment across logo, search, language, account/cart controls, top bar, and category navigation.
- Re-check any unintended template artifacts, navigation wrapping, semantic interactive elements, keyboard access, focus visibility, and dropdown behavior.
- Preserve all existing categories, links, search/cart behavior, language switching, and mobile navigation.

**Hero Slider**
- Re-check whether decorative elements and per-character text markup remain in the template despite their visual effects being disabled.
- Review the hero image/text balance and actual perfume-image crop at each breakpoint.
- Preserve Swiper setup, slide data, autoplay, timing, controls, and existing interactions.

**Product Collections and Cards**
- Re-check the card template structure, click semantics, legacy/commented markup, and interactions.
- Inspect both component styles and relevant global styles (including the category/product collection partials) for conflicting rules before adding overrides.
- Use a flexible grid that responds to available width and item count; do not assume four desktop columns.
- Inspect real product assets before selecting image fitting/cropping behavior. Preserve dynamic image, name, price, ordering, and navigation bindings.

**Inquiries and Reviews**
- Re-check the actual template hierarchy and existing content before proposing composition changes.
- Improve visual hierarchy and responsive balance without inventing contact details, review content, ratings, or claims.
- Preserve all current links, contact methods, translations, and data.

**Footer**
- The latest review considered the existing footer broadly compatible with the approved minimal direction. Do not redesign it merely to create activity.
- Revisit it only if full-page visual verification identifies a specific inconsistency or responsive/accessibility defect.
- The footer is shared with admin; inspect all usages and account for cross-area impact before proposing changes.

### 14.4 Full redesign workflow and acceptance

For each phase:
1. Read all four mandatory documents completely.
2. Inspect the current branch and actual source, including HTML, component SCSS, relevant global SCSS, assets, shared usages, and responsive rules.
3. Identify the visual problem and distinguish confirmed defects from subjective opportunities.
4. Propose the exact file list. Include HTML when necessary; include global styles only with evidence of the conflict and affected usages.
5. Explain the intended design result, preserved functionality, side effects, risks, and verification method for every file.
6. Wait for the user's explicit approval of that phase-specific plan.
7. Implement only the approved presentation changes.
8. Inspect the full diff and confirm that functional bindings and behavior were preserved.
9. Run the Angular build and relevant checks where possible. Visually verify desktop, tablet, mobile, RTL, and LTR where the environment permits.
10. Present evidence and limitations. A phase is not complete solely because its PR was opened or merged.
11. Wait for explicit user acceptance before starting the next phase.
12. Prepare a PR after implementation for user review; never merge without separate explicit approval.

### 14.5 Definition of done for the homepage redesign

The homepage redesign is complete only when:
- All approved homepage areas form a coherent Modern Minimal visual system.
- Desktop, tablet, and mobile layouts are visually balanced and have no unintended overflow or clipping.
- Arabic RTL and English LTR are both checked.
- Product images are clear and not unintentionally distorted or cropped.
- Header, slider, cards, inquiries, reviews, footer, and all existing controls remain functional.
- No live data, product order, route, API, or business behavior has changed.
- The Angular build and applicable checks have been run and their results recorded, or any unavailable check is explicitly documented.
- The complete approved diff has been reviewed.
- The user has explicitly accepted the final result.

**Current instruction to future agents:** Do not interpret the earlier SCSS-only PRs as proof that the Modern Minimal redesign is finished. Continue from the current `main` source, reassess the first three areas where needed, and follow the phase approval gate before making any implementation change.


## 17. Approved typography and English capitalization

The typography pairing is approved project-wide:
- Arabic interface: **Tajawal**.
- English interface: **Nunito Sans**.
- Use Tajawal for Arabic headings and body text, and Nunito Sans for English headings and body text.
- Select the active family from the document direction (`dir="rtl"` for Arabic and `dir="ltr"` for English) through the centralized CSS custom properties.
- Keep the existing Google Fonts loading in `src/index.html`; do not add font dependencies or duplicate font requests.
- Keep Material Icons, Material Symbols, and Font Awesome icon-font declarations independent from the application text families.

Use one responsive type hierarchy based on the centralized `--fs-*` tokens. Semantic headings, body text, supporting text, labels, and controls should use their corresponding roles; use responsive `clamp()` values where appropriate rather than arbitrary fixed sizes.

**English UI capitalization:** use Sentence case for ordinary interface text (for example, “Welcome to our store”). Do not force `uppercase` or `capitalize` through CSS. Preserve official brand names, product names, model names, abbreviations, and their supplied spelling.

This typography decision changes presentation only. Do not rewrite translations, product data, dynamic API content, or other application copy as part of a typography task. CSS can remove forced capitalization but cannot reliably convert arbitrary dynamic strings into true Sentence case.
