# UI/UX Implementation Plan — PerfumeStore-Redesign

> **Status:** Authoritative record of the approved Modern Minimal direction, design constraints, homepage redesign roadmap, and phase gates.
> **Repository:** `hayajnehali/PerfumeStore-Redesign`
> **Target of the current redesign:** Existing storefront homepage and its directly shared presentation components.
> **Scope:** UI/UX presentation only. This document does not grant blanket permission to edit files or begin a phase.

## 1. Purpose, authority, and precedence

This file is the single durable reference for the approved visual direction and the planned work required to bring the existing storefront into a coherent **Modern Minimal – البساطة العصرية** design.

For every UI/UX task, agents must:
1. Follow explicit, current user instructions.
2. Follow `AI_RULES.md` for repository policy and the strict UI-only boundary.
3. Follow this document for approved visual decisions, scope, and phase status.
4. Follow `AGENTS.md` for the mandatory approval workflow.
5. Use `UI_UX_PROJECT_REFERENCE.md` as the technical architecture map.
6. Inspect current source code to verify actual markup, styles, bindings, behavior, shared usages, and dependencies.

If documents conflict, do not silently guess or reconcile a material conflict. Report it and follow the higher-precedence instruction. Current source is authoritative for what the application currently does; it does not override approved design decisions.

**This plan is not blanket implementation approval.** Every phase requires a fresh source review, a precise file-level plan, and the user's explicit approval before any file is changed.

## 2. The only approved design direction: Modern Minimal

**Modern Minimal – البساطة العصرية** is the only approved visual direction.

The goal is a clean, contemporary, product-focused storefront where the perfume imagery and existing content are clear, navigation is intuitive, and every section feels like part of one consistent design system.

Do not mix in or revive:
- Luxury Editorial or classic luxury styling.
- Dark Luxury or dark/gold visual themes.
- Gold accents or unapproved brand colors.
- Ornamental, baroque, glossy, ornate, or unnecessarily elaborate effects.
- Heavy gradients, decorative radial shapes, excessive shadows, or motion used only for spectacle.

Old source styles, comments, assets, screenshots, and earlier design experiments do not constitute approval to reuse a different visual direction.

## 3. Approved color foundation

| Role | Approved value | Intended use |
|---|---|---|
| Main surface | `#FFFFFF` | Main page and card backgrounds |
| Alternate surface | `#F7F7F7` | Subtle section/background separation |
| Primary text | `#202020` | Headings and important text |
| Secondary text | `#777777` | Supporting text and metadata |
| Borders/dividers | `#EAEAEA` | Quiet separators and outlines |
| Primary buttons | `#202020` | Main action surfaces with readable contrast |

Rules:
- Keep the palette restrained and consistent across the storefront.
- Do not add gold, new accent colors, gradients, or brand colors without explicit approval.
- Preserve status colors only where they carry existing functional meaning; do not repurpose them as decoration.
- Verify contrast for text, controls, hover, focus, and disabled states.
- Legacy SCSS variables are not approval to use their values in new storefront styling.

## 4. Core Modern Minimal principles

- **Clear hierarchy:** users can quickly identify navigation, section headings, product names/prices, and primary actions.
- **Simple geometry:** restrained borders, consistent corner treatment, and clean section boundaries.
- **Purposeful whitespace:** consistent, intentional spacing without overcrowding or excessive empty space.
- **Restrained typography:** readable sizes, weights, and line heights. Font-family decisions remain open until approved.
- **Product-first imagery:** existing product/perfume images remain clear, correctly proportioned, and not unintentionally cropped.
- **Consistency:** repeated elements use coherent alignment, spacing, card structure, and interaction states.
- **Minimal motion:** motion is subtle and purposeful, performs well, and respects `prefers-reduced-motion`.
- **Accessibility:** semantic markup, keyboard access, visible focus, readable contrast, useful labels, and touch-friendly targets.
- **Responsive by design:** layouts adapt to available space and content rather than relying on arbitrary fixed dimensions.
- **No visual-only deception:** never make a control look interactive if it is not, and never remove or disable a working control to simplify the appearance.

## 5. Approved storefront homepage composition

The existing homepage composition remains:
1. Header and navigation.
2. Hero/slider.
3. Product collections.
4. Inquiries/contact section.
5. Reviews section.
6. Simple footer.

The design work may improve the presentation and, when needed, the presentation-only HTML structure of these existing sections. It must not reorder sections, activate commented-out sections, remove content, or change page composition without a separate explicit decision.

### Section-level visual intent

- **Header:** clean white surface, compact but comfortable height, clear alignment of existing logo/search/language/cart areas, and simple navigation without ornamental decoration.
- **Navbar:** balanced spacing and typography, understandable hierarchy, clear active/hover/focus states, and usable dropdowns on pointer and keyboard/touch devices.
- **Hero:** existing perfume/product image remains the visual focus; copy is concise and readable; controls are simple and discoverable.
- **Product collections:** consistent cards, legible names and prices, product imagery that is not distorted/cropped unintentionally, and a flexible grid that responds to available width and actual item count.
- **Inquiries:** existing contact methods and information are easy to scan; existing links remain intact.
- **Reviews:** existing review content and sources have clear hierarchy and consistent spacing.
- **Footer:** simple information hierarchy, readable links, existing language/payment information, and consistent alignment. The latest review found it broadly aligned with the direction; do not redesign it without a concrete verified issue.

The category and About sections are commented out in the inspected homepage template. Do not activate, remove, or rearrange them as part of this roadmap.

## 6. Responsive and language requirements

All approved storefront work must support:
- Desktop at more than one viewport width.
- Tablet.
- Mobile.
- Arabic RTL.
- English LTR.

Implementation guidance:
- Prefer logical CSS properties such as `margin-inline`, `padding-inline`, `inset-inline`, and logical border properties.
- Avoid hard-coded left/right assumptions unless the component genuinely requires them.
- Avoid fixed column counts that create awkward gaps or oversized cards at different desktop widths.
- Check text wrapping, navigation, slider controls, product grids, image ratios, footer, horizontal overflow, and touch targets.
- Preserve current language switching, translation keys, and translation data.
- Do not hard-code Arabic/English replacement text into templates where translations already exist.

## 7. Decisions that remain open

Do not invent, silently finalize, or change:
- Store/brand name and brand messaging.
- Final logo or logo treatment.
- Font pairing or external font loading.
- Photography/art direction or new imagery.
- Detailed compositions beyond the approved existing homepage sections.
- New accent colors, gradients, shadows, radii, or motion systems beyond the approved principles.
- Redesign/activation of admin pages, category/About sections, or other routes.

If a design phase cannot be completed without one of these decisions, stop and ask the user. Do not add dependencies, external fonts, external services, or assets of unclear provenance.

## 8. UI-only implementation boundary

The redesign is strictly presentation-only.

### Allowed after explicit phase approval
- HTML templates and semantic markup used only to present existing information and existing functionality.
- SCSS/CSS for layout, spacing, typography, colors, borders, responsive behavior, and visual states.
- Presentation-only asset adjustments only when separately approved.
- TypeScript only if strictly necessary for presentation-only behavior, with a clear explanation why HTML/SCSS cannot achieve the result and separate explicit approval of the exact TypeScript file and change.

### Strictly prohibited
Do not change:
- DTOs, models, entities, interfaces, enums, API contracts, endpoints, or payloads.
- Business logic, calculations, validation rules, data transformations, or data ownership.
- Services, repositories, database access, persistence, or backend behavior.
- Authentication, authorization, permissions, tokens, sessions, guards, routes, redirects, or navigation behavior.
- Existing data bindings, service calls, event meanings, control flow, or functional controls.
- Existing workflows such as search, sorting, filters, pagination, product variants, cart, checkout/payment, dialogs, forms, upload, and account actions.
- Dependencies, Angular/TypeScript versions, architecture, or framework configuration.

Never replace live data with mock or hard-coded content. Never hide, remove, bypass, or disable a feature to simplify the design.

**Semantic HTML caution:** changing a clickable `div` to an anchor/button may be considered only when the current action, destination, keyboard behavior, and event semantics can be preserved exactly. If that cannot be proven from source, stop and request a separate decision. Do not alter routes or interaction behavior under the label of accessibility.

If a visual requirement conflicts with this boundary, stop and present the smallest additional scope for approval.

## 9. Component standards

| Area | Modern Minimal expectation |
|---|---|
| Header | White, clean, balanced alignment, restrained separators, no ornamental decoration |
| Navbar | Simple hierarchy, balanced spacing, clear active/hover/focus states, accessible dropdown behavior without changing navigation |
| Hero/slider | Product-first image, concise readable copy, minimal controls, no unnecessary shapes/effects |
| Product cards | Consistent image area, aligned names/prices, restrained borders/shadows, clear existing click affordance |
| Collections | Flexible responsive grid, balanced incomplete rows, consistent gaps, no forced four-column desktop layout |
| Inquiries | Clear contact methods and existing links, minimal visual noise |
| Reviews | Readable existing content, consistent card spacing, clear information hierarchy |
| Footer | Simple information hierarchy, readable links, existing language/payment areas; retain current design if it meets the standard |
| Admin | Out of scope for this storefront roadmap; preserve existing Material/Bootstrap controls and admin workflows |

For each phase, inspect the actual component template, styles, global styles, shared component usages, and responsive rules before selecting final files.

## 10. Current audit observations to revalidate

The following items were reported during the latest homepage review. They are **inspection leads, not permission to edit and not a substitute for rechecking current source**. Verify each one during its relevant phase and only include confirmed issues in that phase's approved plan.

### Header and Navbar
- A stray `>` was observed after the search component in `user-layout.component.html`.
- Some clickable presentation elements appeared to use generic `div`/`span` elements.
- A category dropdown appeared to rely on hover behavior.
- Repeated/overlapping SCSS rules were observed.
- Recheck layout wrapping, alignment, and total header height.

### Hero Slider
- Decorative markup was observed even though related effects appeared visually hidden by CSS.
- Copy was split into per-character elements while the corresponding reveal animation appeared disabled.
- A white text card/shadow treatment may compete with the image.
- Existing image styles may use `object-fit: cover`; inspect actual assets and rendering before changing fit/cropping.
- Preserve Swiper, slide data, existing controls, and interactions.

### Product Collections and Cards
- The collection grid appeared to use fixed desktop/tablet/mobile column counts rather than fully adapting to available width and item count.
- Global `_category-section.scss` styles appeared to impose legacy card geometry, image cropping, and motion that may conflict with component styles.
- Some product-card markup appeared to use a clickable `div`.
- Old commented/duplicated markup and decorative heading lines were observed.
- Recheck the shared image component boundary: do not force image behavior from a parent stylesheet if doing so would cross component encapsulation or break other usages.
- Test 5, 6, 7, and 8 products where safely possible; do not distort cards or stretch a lone final card unnaturally.

### Inquiries and Reviews
- The inquiries section appeared to use three fixed columns with limited visual hierarchy.
- The reviews section appeared to show two similar horizontal cards; assess balance and readability.
- Preserve existing contact details, translations, external links, review data, and delivery information.

### Footer
- The latest review found the footer broadly consistent with the approved palette and simple visual direction.
- Prefer no changes unless source review or visual QA identifies a specific issue.
- Remember that the footer component is shared with other application areas; any change may affect more than the storefront.

### Global styles
- Global Sass files, including `_base.scss`, `_header.scss`, `_hero.scss`, `_footer.scss`, and `_category-section.scss`, may influence component presentation through `src/assets/sass/style.scss`.
- Inspect actual imports, selector specificity, and all usages before changing a global rule.
- Prefer scoped fixes. A global style change requires explicit justification and a phase-level file approval because it can affect other routes/components.

## 11. Mandatory AI workflow

### Before every UI/UX task
1. Read `AI_RULES.md`, `AGENTS.md`, `UI_UX_IMPLEMENTATION_PLAN.md`, and `UI_UX_PROJECT_REFERENCE.md` completely.
2. Confirm the repository is `PerfumeStore-Redesign`; never modify the original `GhorabTech` repository.
3. Inspect current branch/status and the relevant source files.
4. Inspect templates, component styles, global styles, shared usages, responsive rules, and bindings/events relevant to the task.
5. Verify all audit observations and candidate file paths against current source.
6. Identify what must remain unchanged: data bindings, inputs/outputs, event meanings, routes, service calls, controls, and workflow.
7. Separate verified facts from assumptions and open design decisions.

### Before every implementation phase
1. Present the issue and intended outcome.
2. List every exact file to be created, modified, deleted, moved, or renamed.
3. Explain the change planned for each file, why it is needed, expected result, risks/side effects, and verification method.
4. State explicitly that HTML and SCSS are within the approved presentation-only scope where required; do not imply that all HTML changes are automatically approved.
5. Wait for the user's explicit approval of that exact phase plan.
6. If any additional file or scope becomes necessary, stop and request separate approval.

### After approval
1. Implement only the approved files and scope.
2. Do not add dependencies, refactor unrelated code, or alter behavior.
3. Inspect the complete diff and prove that only approved files changed.
4. Run available build/tests/lint checks where possible.
5. Verify desktop/tablet/mobile and RTL/LTR where possible.
6. Report exact files, checks, results, screenshots/evidence where available, and remaining limitations.
7. Stop and wait for the user's explicit acceptance before starting the next phase.

Never claim a build, test, browser inspection, commit, push, PR, merge, or deployment succeeded unless the tool result confirms it.

## 12. Review and acceptance checklist

- [ ] The result follows Modern Minimal only.
- [ ] Only the approved palette is used; no gold, dark-luxury, ornamental, glossy, or unnecessary decorative styling.
- [ ] The existing homepage section order and composition are preserved.
- [ ] Existing live content, data bindings, product ordering, links, and translations are preserved.
- [ ] All existing functional controls and workflows remain unchanged.
- [ ] HTML changes, if any, are semantic/presentation-only and preserve the exact existing action semantics.
- [ ] No prohibited API, DTO, model, service, route, auth, data, or business-logic files changed.
- [ ] Product images are not distorted or unintentionally cropped.
- [ ] Grid adapts to width and item count without forced four-column desktop behavior.
- [ ] Arabic RTL and English LTR are checked.
- [ ] Desktop, tablet, and mobile are checked.
- [ ] Keyboard focus, contrast, labels, dropdown usability, and reduced-motion behavior are considered.
- [ ] Shared/global style side effects are checked.
- [ ] Complete diff contains only approved files and changes.
- [ ] Build/tests/lint outcomes are reported accurately.
- [ ] Unverified behavior and pending manual QA are explicitly identified.

## 13. Approved storefront redesign roadmap

> **Roadmap approval:** The user approved a comprehensive Modern Minimal review and the sequential phase-based approach on 2026-12-01.
> **Important:** This is approval of the roadmap and process, not blanket approval to modify every listed component or file. Each phase still requires its own exact plan and approval.

### 13.1 Binding decisions

1. Modern Minimal is the only approved visual direction.
2. The approved palette in Section 3 is fixed.
3. The existing storefront homepage composition and section order remain unchanged.
4. Product collections must use a flexible, visually balanced responsive grid; do not force four columns at all desktop widths.
5. Preserve all existing live data, content, ordering, links, translations, controls, interactions, and workflows.
6. HTML and SCSS may be used for presentation-only changes after exact file-level approval. TypeScript is not part of the current roadmap.
7. Work one phase at a time. Review and verify each phase, present the evidence, and wait for explicit user acceptance before starting the next.
8. Do not silently expand scope. A shared/global file or additional template not in the approved phase plan requires a revised plan and approval.

### 13.2 Phase order, goals, and candidate areas

Candidate paths below are **starting points only**. Recheck current source and present the final exact file list before each phase. A phase may include relevant HTML and SCSS templates where needed to achieve the approved presentation. Do not assume that every candidate file must change.

#### Phase 1 — Header and Navbar: comprehensive Modern Minimal review

Candidate areas:
- `src/app/features/user/layout/user-layout/user-layout.component.html`
- `src/app/features/user/layout/user-layout/user-layout.component.scss`
- Navbar component HTML and SCSS under `src/app/shared/component/navbar/`
- Top-header component HTML and SCSS under `src/app/shared/component/top-header/`
- A global style file only if source analysis proves a specific conflict and that file is included in the approved plan.

Goals:
- Create a coherent clean header with balanced alignment of existing logo, search, language, cart, and navigation elements.
- Resolve unintended wrapping and spacing without hiding categories or removing controls.
- Review the semantic structure of existing interactive elements; improve markup only if current behavior can be preserved exactly.
- Ensure dropdown/menu usability for pointer, keyboard, and touch without changing routes or navigation behavior.
- Remove confirmed redundant presentation markup only when it has no functional/data role and is included in the approved plan.

Acceptance criteria:
- Header and navigation are visually balanced and consistent with Modern Minimal.
- No unintended isolated navigation row or excessive header height.
- Every existing item, link, and control remains available and behaves as before.
- Desktop/tablet/mobile and RTL/LTR are checked.

#### Phase 2 — Hero Slider: comprehensive Modern Minimal review

Candidate areas:
- `src/app/features/user/layout/slider-home/slider-home.component.html`
- `src/app/features/user/layout/slider-home/slider-home.component.scss`
- A global hero style only if confirmed necessary and explicitly approved.

Goals:
- Make the existing perfume/product image the clear visual focus.
- Refine text hierarchy, positioning, spacing, and readability.
- Review and simplify presentation-only decorative markup only when safe and approved.
- Check image ratios, object-fit, object-position, and actual image assets to avoid distortion or unintended product cropping.
- Retain existing Swiper configuration, slide data, navigation, controls, and interactions.

Acceptance criteria:
- Image and copy are balanced at desktop, tablet, and mobile.
- Images remain undistorted and the perfume subject is not unintentionally cropped.
- Existing slider behavior and content remain unchanged.
- Text and controls remain readable and usable in RTL/LTR.

#### Phase 3 — Product Collections and Cards: comprehensive Modern Minimal review

Candidate areas:
- `src/app/features/user/user-shared-section/product-collection-section/product-collection-section.component.html`
- `src/app/features/user/user-shared-section/product-collection-section/product-collection-section.component.scss`
- `src/assets/sass/_category-section.scss` or its actual current equivalent/import, only if confirmed to conflict and explicitly included in the phase plan.
- Shared image component files only if source inspection proves a safe, necessary, presentation-only change and they are explicitly approved.

Goals:
- Build a flexible responsive grid that adapts to available width and actual item count.
- Review 5, 6, 7, and 8 item cases, including incomplete final rows.
- Keep card widths/gaps balanced; do not stretch a lone final card unnaturally or leave avoidable large gaps.
- Standardize image area, card alignment, product-name readability, and price placement.
- Inspect real product image assets and the image component's encapsulation before changing fit/cropping behavior.
- Remove confirmed obsolete presentation-only markup or decorative heading treatment only if included in the approved plan.
- Resolve conflicting global/component rules without broad unintended effects.

Acceptance criteria:
- Grid adapts to available width rather than enforcing four columns at all desktop sizes.
- Item counts produce balanced rows and consistent card dimensions.
- Images are not distorted or unintentionally cropped.
- Names and prices are readable and aligned.
- Existing product data, ordering, links, click targets, and interactions are unchanged.
- Other components using global styles or shared image components are not unintentionally affected.

#### Phase 4 — Inquiries and Reviews: comprehensive Modern Minimal review

Candidate areas:
- `src/app/features/user/user-shared-section/inquiries-section/inquiries-section.component.html`
- `src/app/features/user/user-shared-section/inquiries-section/inquiries-section.component.scss`
- `src/app/features/user/user-shared-section/reviews-section/reviews-section.component.html`
- `src/app/features/user/user-shared-section/reviews-section/reviews-section.component.scss`

Goals:
- Improve hierarchy and organization of existing contact methods, icons, headings, and supporting copy.
- Review the current fixed-column arrangement and adapt it where appropriate.
- Improve the balance and readability of existing review content and delivery information.
- Preserve all existing contact details, translations, review data, external links, and interactions.
- Do not invent content or change review/contact meaning.

Acceptance criteria:
- Contact methods are easy to scan and visually consistent.
- Reviews and delivery information have clear hierarchy and spacing.
- No existing content, contact value, review, link, or behavior is changed or removed.
- Desktop/tablet/mobile and RTL/LTR remain readable.

#### Phase 5 — Footer: verify, change only if justified

Candidate areas:
- `src/app/shared/component/footer/footer.component.html`
- `src/app/shared/component/footer/footer.component.scss`

Goals:
- First assess whether the existing footer already meets Modern Minimal.
- The latest audit found it broadly compatible; prefer retaining it unchanged if confirmed.
- If a concrete issue is verified, improve grouping/alignment and typography while preserving existing links, language controls, payment information, and behavior.
- Check shared usage because the footer may appear outside the storefront.

Acceptance criteria:
- No change is made merely for the sake of changing something.
- If changed, all existing links and controls remain functional.
- No unwanted visual or layout regression occurs in other areas using the shared footer.
- Responsive and RTL/LTR behavior is checked.

#### Phase 6 — Full-page verification and consistency audit

This is a verification phase, not advance permission for extra code changes.

Verification matrix:
- Desktop at multiple widths, tablet, and mobile.
- Arabic RTL and English LTR.
- Header alignment, wrapping, dropdowns, and controls.
- Hero image integrity, cropping, text, and slider interactions.
- Product grids with 5, 6, 7, and 8 items where safe test data or live content permits.
- Product image integrity, card alignment, names, prices, and click targets.
- Inquiries, reviews, footer, links, and existing interactive controls.
- Horizontal overflow, clipped text, spacing consistency, keyboard focus, contrast, and touch targets.
- Shared/global style side effects.
- Angular build and applicable tests/lint checks where environment and permissions permit.
- Final diff review against all approved file lists.

Any issue requiring code changes beyond already approved scope must be documented as a separate plan and approved before implementation.

### 13.3 Mandatory phase gate

For each phase, follow this sequence without skipping steps:

1. Read all four required documents completely.
2. Inspect current source, templates, styles, global imports, shared usages, and functional bindings.
3. Revalidate candidate files and report the exact final file list.
4. Present the precise changes, expected visual result, risks/side effects, and verification method for every file.
5. Wait for explicit approval of that exact phase plan.
6. Implement only the approved scope.
7. Inspect the complete diff and verify no unrelated or prohibited changes occurred.
8. Run available checks and visual verification where possible; distinguish verified results from assumptions.
9. Present changed files, evidence/screenshots where available, build/test results, and remaining limitations.
10. Stop and wait for explicit user acceptance before beginning the next phase.

If user feedback requires changes to the current phase, present a precise follow-up plan and obtain approval before editing.

### 13.4 Implementation constraints

- HTML and SCSS are allowed only for approved presentation-only changes within the exact phase file list.
- TypeScript is outside the current roadmap unless a separate, narrowly scoped proposal is approved.
- No API, DTO, model, service, route, guard, authentication, data, business-logic, validation, dependency, or backend changes.
- Do not introduce mock data, hard-coded product content, replacement imagery, new fonts, dependencies, or brand colors.
- Do not activate commented-out homepage sections, change section order, or alter the approved page composition.
- Inspect global style imports and shared component usages before modifying global/shared files.
- Keep the original `GhorabTech` repository untouched.
- Repository actions (commit, push, PR, merge, deploy) require the user's authorization under the repository workflow. Never merge without separate explicit approval.

### 13.5 Phase status tracking

Statuses must reflect verified repository history and actual review state. A merged earlier implementation does not automatically mean the comprehensive Modern Minimal design has been completed or visually accepted.

| Phase | Earlier implementation history | Current comprehensive redesign status |
|---|---|---|
| 1 — Header and Navbar | Earlier SCSS-only work merged in PR #6; PR #7 was closed as a duplicate | Reassessment/rework required under this expanded HTML + SCSS review |
| 2 — Hero Slider | Earlier SCSS-only work merged in PR #8 | Reassessment/rework required under this expanded HTML + SCSS review |
| 3 — Product Collections and Cards | Earlier SCSS-only work merged in PR #9 | Reassessment/rework required under this expanded HTML + SCSS review |
| 4 — Inquiries and Reviews | No phase implementation recorded in this roadmap | Not started |
| 5 — Footer | Earlier visual styling exists; latest audit found it broadly aligned | Verification required; change only if a concrete issue is confirmed |
| 6 — Full-page verification | No complete cross-device/RTL/LTR verification recorded | Not started |

**Current project state:** Modern Minimal is the approved design direction. Earlier PRs #6, #8, and #9 are merged historical implementations, not proof that the comprehensive redesign and visual QA are complete. The next implementation task must begin with a fresh Phase 1 source inspection and a new exact file-level plan. No new implementation phase is authorized by this status statement alone.

## 14. Change history

- **Modern Minimal approved:** main surface `#FFFFFF`, alternate surface `#F7F7F7`, primary text `#202020`, secondary text `#777777`, borders `#EAEAEA`, primary buttons `#202020`.
- **Existing homepage composition retained:** header, hero, product collections, inquiries, reviews, and simple footer.
- **Flexible product grid approved:** do not force a fixed four-column layout across all desktop widths.
- **Expanded presentation scope clarified on 2026-12-01:** HTML templates may be changed alongside SCSS when necessary for presentation-only improvements, subject to exact file-level approval. This does not authorize TypeScript, functional, API, data, or business-logic changes.
- **Comprehensive redesign review approved on 2026-12-01:** earlier SCSS-only PRs are to be reassessed against the full Modern Minimal experience; phases remain sequential and individually gated.
- This file is the binding record of approved design decisions and the roadmap. Do not silently alter these decisions.
