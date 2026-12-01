# UI/UX Project Reference — PerfumeStore-Redesign

> **Purpose:** A design-architecture map for AI assistants. Read this document before analyzing, proposing, or implementing any UI/UX task.
> **Repository:** `hayajnehali/PerfumeStore-Redesign`
> **Inspected baseline:** `main` at `f387f3f513a791eb92fc30493cce364264426de6`.
> **Evidence labels:** **Verified** = confirmed in repository source/config; **Observed** = visible pattern or issue in inspected source; **Needs inspection** = verify the exact implementation before relying on it.

## 1. Mandatory use and precedence

For every layout, visual design, styling, responsive, typography, asset, or UI-component task:

1. Read `AI_RULES.md` completely.
2. Read this document completely.
3. Read `AGENTS.md` and obey its approval workflow.
4. Inspect the current source files relevant to the requested page/component and search their usages.
5. Verify documented facts against current source; code may evolve and is authoritative for current implementation.

Explicit user instructions and `AI_RULES.md` define policy and scope. `UI_UX_IMPLEMENTATION_PLAN.md` is the binding source for approved visual decisions. This document describes the technical design architecture; it does not grant permission to edit files or override the strict UI-only boundary.

## 2. Project purpose and design direction

### 2.1 Application areas

**Verified:** The Angular application contains two major UI surfaces:

- **Storefront/customer experience:** product discovery, categories, product details, cart, payment/checkout, registration, and informational pages.
- **Admin experience:** dashboard and management screens for users, sliders, products, categories, product attributes, carts, product collections, and delivery settings.

Shared UI components, services, models, localization files, and assets support both areas.

### 2.2 Approved visual direction

**Verified decision:** The only approved direction is **Modern Minimal**, as defined in `UI_UX_IMPLEMENTATION_PLAN.md`. The previous luxury direction is superseded and must not be reused or blended into new work.

The approved core palette is:
- Main surface: `#FFFFFF`
- Alternate section surface: `#F7F7F7`
- Primary text: `#202020`
- Secondary text: `#777777`
- Borders/dividers: `#EAEAEA`
- Primary buttons: `#202020`

Do not introduce gold accents, dark-luxury palettes, ornate details, glossy effects, or unnecessary decoration.

**Still undecided — never assume approval:** final brand/store name, logo, photography/art direction, and detailed page-specific compositions. Existing assets and SCSS tokens describe the current implementation; they do not automatically become approved brand decisions. The approved palette above is the exception and must be treated as fixed.

### 2.3 Design objectives

For approved work, aim for a clean storefront with clear hierarchy, restrained typography, purposeful spacing, consistent product imagery, simple components, responsive layouts, correct Arabic RTL and English LTR, accessible semantic markup, visible focus states, readable contrast, and touch-friendly controls. These are visual objectives, not permission to change page composition, workflows, or business behavior.

## 3. Technology and rendering baseline

| Area | Observed baseline |
|---|---|
| Framework | Angular; project policy records 20.3.x |
| Language | TypeScript; project policy records 5.9.x |
| Architecture | NgModules; component schematic has `standalone: false` |
| Styling | SCSS |
| CSS framework | Bootstrap 5.3.3 baseline in project policy; verify lockfile for exact installed version |
| UI library | Angular Material is present and used by existing UI |
| Carousel | Swiper Element; registered in user module |
| Localization | `@ngx-translate/core`, JSON under `src/assets/i18n` |
| Notifications | `ngx-toastr` configured in AppModule |

### Workspace style configuration

**Verified in `angular.json`:** build/test styles include Angular Material's `azure-blue.css`, Bootstrap CSS from `node_modules`, Toastr CSS, and `src/assets/sass/style.scss`. Bootstrap bundle JS is configured in workspace scripts.

`src/styles.scss` exists but is not listed in the inspected Angular build/test `styles` arrays. Do not assume it is the active global style entry. Re-check `angular.json` before editing.

Preserve NgModules, current Angular/Bootstrap/SCSS stack, Material behavior, Swiper, and existing dependencies. Do not introduce a UI framework, migrate architecture, or install/upgrade/remove packages without a separate approved plan.

## 4. Repository map

| Path | Responsibility | Design relevance |
|---|---|---|
| `src/app/app.routes.ts` | Root route composition | Identifies storefront/admin layout boundaries; routes are protected |
| `src/app/app.module.ts` | Root module, translation, auth initialization, providers | App-wide behavior; not a styling target |
| `src/app/core/` | Base classes and core config/models | Usually not visual |
| `src/app/features/user/` | Storefront features/pages | Main customer UI |
| `src/app/features/admin/` | Admin modules/pages/layout | Admin UI |
| `src/app/shared/component/` | Reusable components | Changes may affect multiple pages |
| `src/app/shared/services/` | Shared services | Behavior/data layer; prohibited for UI-only work |
| `src/app/model/` | Models/contracts | Prohibited for UI-only work |
| `src/assets/sass/` | Global SCSS tokens/partials | Main global styling system |
| `src/assets/img/` | Logos, imagery, icons | Visual asset inventory |
| `src/assets/i18n/` | Arabic/English translations | Localization resources |
| `public/` | Public workspace assets | Inspect before adding assets |

Inventory at the inspected baseline: 549 files under `src/`; 61 under user features; 106 under admin features; 104 under shared components; 24 shared services; 25 models; 33 SCSS files; 141 image assets; 2 localization JSON files. Counts can change.

The root `docs/` folder contains a large static/published build tree. Treat it as deployment/build output, not Angular source. Do not modify it as a side effect unless explicitly approved.

## 5. Root routing and application composition

**Verified in `src/app/app.routes.ts`:**

- `/user` → `UserLayOutComponent`, with lazy-loaded user feature module.
- `/user/overview` → shared overview pages module.
- `/admin` → `AdminLayOutComponent`, with lazy-loaded admin feature module.
- `/admin/overview` → shared overview pages module.
- Both main areas use `authChildGuard` via `canActivateChild`.
- `/` and unknown top-level paths redirect to `/user`.

Do not change route paths, guards, redirects, navigation, route metadata, lazy loading, or URL behavior during design work.

### Conceptual layout tree

```text
AppComponent
└── AppRoutingModule
    ├── /user → UserLayOutComponent
    │   ├── Top Bar
    │   ├── Store Header (search / logo / account / cart)
    │   ├── Desktop Category Navbar
    │   ├── Navigation Side Panel
    │   ├── Cart Side Panel
    │   ├── Router Outlet (store pages)
    │   ├── Shared Footer
    │   └── WhatsApp action
    └── /admin → AdminLayOutComponent
        ├── Responsive / collapsible Sidebar
        └── Content
            ├── Admin Header Section
            ├── Router Outlet (admin pages)
            └── Shared Footer
```

This is a template-based conceptual map. Confirm actual CSS visibility and runtime behavior before editing.

## 6. Storefront architecture

### 6.1 Storefront shell: UserLayOutComponent

Files:
- `src/app/features/user/layout/user-layout/user-layout.component.html`
- `src/app/features/user/layout/user-layout/user-layout.component.scss`
- `src/app/features/user/layout/user-layout/user-layout.component.ts`

Verified template responsibilities:
- Start-position Material sidenav for category/navigation.
- End-position Material sidenav for cart preview.
- Top bar.
- Header with desktop search, language control, logo, login/logout, cart count and total.
- Desktop category navbar.
- Router outlet.
- Shared footer.
- WhatsApp contact action.
- Mobile menu icon and side navigation behavior.

This is a high-impact shared shell. Changes can affect every storefront route. Inspect the component TS, services, child components, bindings, and all usages. Preserve open/close behavior, cart data, route navigation, and events.

### 6.2 Header building blocks

| Component | Source path | Responsibility |
|---|---|---|
| Top bar | `src/app/shared/component/top-header/` | Top information strip |
| Search | `src/app/features/user/user-shared-section/search/` | Search UI |
| Navbar | `src/app/shared/component/navbar/` | Category navigation |
| Language button | `src/app/shared/component/language-button/` | Language selection |
| Login/logout | `src/app/shared/component/login-logout-button/` | Account action |
| Side cart | `src/app/features/user/layout/card-sidenav/` | Cart preview panel |
| Footer | `src/app/shared/component/footer/` | Shared footer |

Search usages before changing a shared component. Preserve all inputs/outputs, event meanings, bindings, routes, service calls, and data.

### 6.3 Home page

Files: `src/app/features/user/main/main.component.{html,scss,ts}`.

**Verified template order:**
1. `app-slider-home`
2. `app-product-collection-section`
3. `app-inquiries-section`
4. Divider
5. `app-reviews-section`

Category section and About are commented out in the inspected template. Do not uncomment/remove/activate sections as an incidental design change.

### 6.4 Hero slider

Files: `src/app/features/user/layout/slider-home/`.

Observed:
- Swiper-based full-width hero.
- Image Ken Burns scaling.
- Decorative radial shapes.
- Text card, accent line, slide counter, social links.
- Animated active-slide text reveal.
- Responsive rules at 992px, 576px, and 400px.
- Mobile uses aspect-ratio sizing and hides selected decorative/navigation elements.

Preserve slide data, autoplay/timing, Swiper setup, active-state classes, controls, and events. Styling may change appearance only.

### 6.5 Home content sections

| Section | Source directory | Responsibility |
|---|---|---|
| Product collections | `features/user/user-shared-section/product-collection-section/` | Collection headings and product cards |
| Category section | `features/user/user-shared-section/category-section/` | Category presentation; not currently in home template |
| Inquiries | `features/user/user-shared-section/inquiries-section/` | Inquiry/contact section |
| Reviews | `features/user/user-shared-section/reviews-section/` | Review section |
| Search | `features/user/user-shared-section/search/` | Search interface |

Observed collection card: first product image when present, localized product name, and first variant price/currency. Route navigation is attached to the card. Preserve dynamic image source, fallback, price/name bindings, and routerLink.

### 6.6 Category, listing, and product detail

Routes from `src/app/features/user/category/category-routing.module.ts` (under `/user/category`):

| Child path | Component | Purpose |
|---|---|---|
| `:id/product-category` | ProductCategorySectionComponent | Category/product-category grid |
| `:id/product-category/:productCategoryId` | ProductCategorySectionComponent | Selected product category |
| `:id/product-category/:productCategoryId/product` | ProductSectionComponent | Product listing |
| `:id/product-category/:productCategoryId/product/:productId` | ProductViewComponent | Product detail |
| `list-product/:nameOfProduct` | ProductSectionComponent | Listing/search-style route |
| `view-product/:productId` | ProductViewComponent | Product detail |

Observed page elements:
- **Product category:** breadcrumb context, description, category cards, image carousel, empty state, paginator, sort.
- **Product listing:** breadcrumb, sort dropdown, product grid, images, localized names, first variant price, empty state, pagination.
- **Product detail:** image gallery/thumbnails, product information, price, stock state, variant/customization options and controls.

Product detail controls are functional. Preserve selected/disabled states, validation, stock display, quantity, add-to-cart, all bindings, and workflows.

### 6.7 Cart, payment, registration, authentication

| Feature | Source path |
|---|---|
| Cart view | `src/app/features/user/cart/cart-view/` |
| Cart item list | `src/app/features/user/cart/cart-item-list/` |
| My cart list | `src/app/features/user/cart/my-cart-list/` |
| Payment | `src/app/features/user/payment/` |
| Registration | `src/app/shared/component/registration/` |
| Login | `src/app/shared/component/login/` |
| Login/registration wrapper | `src/app/shared/component/login-regestration/` |
| Email confirmation | `src/app/shared/component/confirm-email/` |

These represent workflows. Preserve controls, validation, loading/error/success states, totals, payment steps, API calls, and navigation.

### 6.8 Shared informational pages

Under `src/app/shared/component/overview/`: About, Contact, Privacy, Terms, and their pages routing/module. Root routes mount these under both `/user/overview` and `/admin/overview`. Inspect the actual parent layout/context before changing.

## 7. Admin architecture

### 7.1 Admin shell

Files:
- `src/app/features/admin/layout/admin-layout/`
- `src/app/features/admin/layout/admin-header-section/`

Verified:
- Angular Material sidenav is the desktop sidebar.
- Sidebar supports collapsed state.
- Items are generated from route metadata (`showInSidebar`, `label`, `icon`, optional class).
- Mobile has a full-screen navigation overlay.
- Admin header includes top bar, centered logo, and mobile menu trigger.
- Main content wraps router outlet in a Bootstrap container.
- Shared footer is rendered after content.
- Login/logout and language controls appear in sidebar/mobile navigation.

Preserve dynamic route metadata, active item state, collapsed state, mobile open/close, navigation, and controls.

### 7.2 Admin navigation

Verified in `src/app/features/admin/admin-routing.module.ts`:

| Child path under `/admin` | Feature | Sidebar intent |
|---|---|---|
| empty | Dashboard module | Default, hidden |
| `dashboard` | Dashboard module | Dashboard |
| `users` | User module | User management |
| `slider-list` | Slider list | Slider management |
| `product` | Product list | Product management |
| `category` | Category module | Category management |
| `keyAttribute` | Key Attribute module | Product attributes |
| `cart` | Cart module | Cart/order management |
| `product-collection` | Product Collection module | Collections |
| `delivery` | Delivery module | Delivery settings |

Labels/icons are route metadata used by the UI. Do not alter route metadata or routing to achieve a visual result.

### 7.3 Admin feature groups

| Directory | Observed page types |
|---|---|
| `features/admin/dashboard/` | Dashboard, slider list, slider create/edit |
| `features/admin/user/` | User list |
| `features/admin/category/` | Category list/manage |
| `features/admin/category/product-category/` | Product-category list/manage and nested products |
| `features/admin/category/product-category/product/` | Product list/manage/view |
| `features/admin/key-attribute/` | Attribute list/manage and attribute values |
| `features/admin/cart/` | Cart list and cart item list |
| `features/admin/product-collection/` | Collection search/manage, selectors, dialogs |
| `features/admin/delivery/` | Delivery zone/time-slot lists and manage dialogs |

Common admin patterns include page headers, filters, forms, tables, pagination, dialogs, image upload, status/empty states, and charts. Inspect exact templates before modifying a screen.

### 7.4 Shared admin primitives

Relevant shared UI includes search page, page header, header actions, filters, grid/table result and column directives, pagination, date/time controls, form errors, image/multi-image upload, dialogs/modals, charts, buttons, and no-data states. Shared changes may affect multiple features; inspect all usages and contracts.

## 8. Shared component catalogue

| Area | Component examples | Visual responsibility |
|---|---|---|
| Shell/navigation | `navbar`, `top-header/top-bar`, `footer` | Navigation and shell |
| Identity/localization | `login`, `registration`, `login-logout-button`, `language-button`, `confirm-email` | Authentication/language UI |
| Product/media | `product-card`, `img/image`, `multi-image-uplode` | Product cards and images |
| Data display | `grid-result`, `search-page`, `pagination`, `no-data` | Lists, filters, empty states |
| Forms/feedback | `form-error`, `email`, date/time controls, buttons | Inputs and feedback |
| Analytics | `charts/chart-bar`, `chart-donut`, `chart-line` | Dashboard charts |
| Informational | `overview/about`, `contact`, `privacy`, `terms` | Content pages |

This is a component-area index, not a complete dependency graph. Search exact usages before touching a shared component.

## 9. Current visual tokens and typography

### 9.1 SCSS colors

Verified in `src/assets/sass/_variable.scss`:

| Token | Current value |
|---|---|
| `$primary-color` | `#03070d` |
| `$secondary-color` | `#888888` |
| `$third-color` | `#68719a` |
| `$white-color` | `#ffffff` |
| `$background-2` | `#f2f2f2` |
| `$heading-color` | `#111111` |
| `$para-color` | `#5c5c5c` |
| `$black-color` | `#000000` |
| `$heading-color-2` | `#323232` |
| `$background` | `#f5f5f5` |
| `$border` | `#ebebeb` |
| `$border-1` | `#e1e1e1` |
| `$accent-gold` | `#d4af37` |
| `$line-color` | `#ddd` |

The same file defines status/action colors (success, danger, warning, info, blue, orange, amber, indigo, purple, cyan, teal, red) and gray-scale tokens. Inspect usage before changing or consolidating tokens. These are legacy/current implementation tokens, not the approved Modern Minimal palette. Do not reintroduce the gold token or any other legacy token into the new storefront direction merely because it exists; use the approved palette in `UI_UX_IMPLEMENTATION_PLAN.md`.

### 9.2 Fonts

Approved typography pairing:
- Arabic: **Tajawal** for headings and body text.
- English: **Nunito Sans** for headings and body text.
- `src/index.html` already loads both families from Google Fonts, alongside Material Icons, Material Symbols Outlined, and Font Awesome 6.5.1. Reuse these existing requests; do not add duplicate font links or dependencies.
- `_typography-system.scss` defines the responsive heading, body, supporting-text, label, control, and dashboard KPI scales using CSS custom properties and `clamp()`.
- `:root[dir="ltr"]` selects Nunito Sans; the default direction selects Tajawal. Keep icon-font declarations independent of these application text families.
- Legacy Sass font variables in `_variable.scss` are compatibility aliases to the centralized direction-aware CSS custom properties, not separate approved font choices.

English ordinary UI copy uses **Sentence case**. Do not force `uppercase` or `capitalize` through CSS. Preserve the supplied spelling of official brand names, product names, model names, and abbreviations. Do not modify translation files or dynamic product/API data to change capitalization; CSS cannot reliably convert arbitrary content into true Sentence case.

### 9.3 Typography usage

The typography system sets responsive heading, body, supporting-text, label, and control roles using centralized CSS custom properties and `clamp()`. Use these tokens consistently rather than introducing competing font families or arbitrary scales. Retain component-specific sizing only where it serves a clear hierarchy and remains responsive.

For ordinary English UI text, use Sentence case and avoid forced uppercase/capitalize transforms. Preserve official names and abbreviations exactly as supplied.

## 10. Global SCSS architecture

### 10.1 Configured entry point

`src/assets/sass/style.scss` is the configured global entry. It imports:

| Partial | Apparent scope (verify selectors/usages) |
|---|---|
| `_variable.scss` | Tokens and variables |
| `_mixins.scss` | Shared SCSS helpers |
| `_product-section.scss` | Product section, breadcrumb, sort patterns |
| `_typography-system.scss` | Global type scale/defaults |
| `_fonts.scss` | Font-loading notes |
| `_base.scss` | Base/global elements |
| `_header.scss` | Header |
| `_hero.scss` | Hero |
| `_home-page.scss` | Home page |
| `_product.scss` | Product UI |
| `_footer.scss` | Footer |
| `_about.scss` | About |
| `_checkout.scss` | Checkout/payment |
| `_responsive.scss` | Responsive overrides |
| `_manage.scss` | Management screens |
| `_btn.scss` | Buttons |
| `_category-section.scss` | Category sections |
| `_product-category.scss` | Product-category pages |
| `_product-view.scss` | Product detail/gallery/variants |
| `_list.scss` | Lists |
| `_dashboard.scss` | Dashboard |
| `_navbarr.scss` | Navigation/mobile menu |
| `_table.scss` | Tables |
| `_card-table.scss` | Card/table patterns |
| `_shopping-cart.scss` | Cart |
| `_no-data.scss` | Empty states |
| `_wizard.scss` | Wizard/step UI |
| `_search-page.scss` | Search/filter pages |
| `_links.scss` | Links |
| `_swiper.scss` | Swiper styles |
| `_slider-shared.scss` | Shared slider styles |
| `_dialog.scss` | Dialogs |

Descriptions are a navigation aid based on filenames and inspected selectors, not proof that a partial affects only one page.

### 10.2 Styling rules for future work

- Search selectors/usages before changing a global partial.
- Prefer component-scoped SCSS for page-specific visuals.
- Use global partials for genuinely shared patterns/tokens only.
- Avoid broad selectors that leak into other features.
- Avoid unnecessary `!important`, duplicate declarations, fragile deep selectors, and behavior-concealing overrides.
- Check Bootstrap/Material specificity and overlays.
- Check RTL/LTR and responsive states.
- Do not reorganize global imports during a local task unless separately approved.

## 11. Responsive behavior and localization

### 11.1 Responsive observations

- Store header switches between desktop search/language/navbar and mobile menu/side navigation.
- Storefront has separate navigation and cart side panels.
- Admin sidebar uses side mode on desktop and overlay mode on mobile.
- Admin has a full-screen mobile navigation overlay.
- Hero has explicit breakpoints at 992px, 576px, and 400px.
- Some product grids use Bootstrap responsive columns/gutters.

There is no single verified global breakpoint contract. Inspect each page and its relevant partial before changing breakpoints.

### 11.2 RTL/LTR

- Translation files: `src/assets/i18n/ar.json` and `src/assets/i18n/en.json`.
- `src/styles.scss` contains `[dir="rtl"]` and `[dir="ltr"]` rules for `.sub-list`.
- Existing SCSS sometimes uses logical properties such as `inset-inline-start/end` and `margin-inline-end`.

For every visual change:
- Test Arabic RTL and English LTR.
- Prefer logical CSS properties and `start/end` alignment over left/right.
- Check icons, breadcrumbs, carousel controls, menus, side panels, forms, and mixed-direction numbers.
- Do not change language-switching logic or translation data as part of styling.

## 12. Assets and branding

**Verified:** `src/assets/img/` contains 141 files at baseline. Groups include `hero/`, `product/`, `projectImg/`, `banner/`, `about/`, `blog/`, `clients/`, `icon/`, `instagram/`, `shop-details/`, `shopping-cart/`, and root-level logos/payment imagery.

The inspected storefront and admin header templates both render `./assets/img/R.png`. Other logo candidates include Ghorab SVGs and other PNGs, but the code alone does not establish which is the final brand logo.

Rules:
- Inspect image appearance, dimensions, quality, and context before reuse.
- Do not use unrelated fashion-template imagery as perfume imagery merely because it exists.
- Do not add unlicensed, watermarked, or externally hosted assets without approval.
- Preserve dynamic image bindings and `app-image` behavior.
- Never replace live product imagery with mock/static/hard-coded imagery.
- Do not replace/recolor/crop a logo until its intended brand status is confirmed.

## 13. Existing patterns, risks, and inconsistencies

### Mixed styling systems
The app combines Bootstrap, Angular Material, global SCSS, component SCSS/CSS, Font Awesome classes, Material icon fonts, and external font links. Make them coherent without replacing functional controls.

### Legacy template traces
Some styles/assets retain generic fashion-store naming (including Male Fashion-related legacy content). This does not prove they are unused. Before removal, search source usages, imports, runtime pages, admin pages, and responsive states.

### Multiple product-card implementations
There is a shared `product-card` component and local product card markup in collection/listing pages. Do not assume they share one implementation. Identify the exact card used on the requested page; component refactors need their own approved scope.

### Material and Bootstrap coexistence
Navigation, paginator, dialog, table, and form UI use Material in places; layout/grids use Bootstrap and custom SCSS. Preserve Material directives, accessibility behavior, forms, and Bootstrap breakpoints.

### Documentation/metadata drift
README describes Angular CLI 18.2.7 while project policy records Angular 20.3.x; use current workspace and lockfile as authority. `src/index.html` includes legacy title/description/keywords such as "Rusul" and "Male_Fashion". Treat these as observed metadata, not approved branding. Do not change them during unrelated design work.

## 14. Strict UI-only extension boundary

This section supplements, but never weakens, `AI_RULES.md`.

**Allowed after explicit approval:** presentation-only HTML/semantic markup, SCSS/CSS, responsive layout, spacing, typography, colors, borders, shadows, visual states, decorative non-functional animations, and approved visual assets. TypeScript only when strictly necessary for presentation-only behavior, with an explanation why HTML/SCSS cannot achieve it.

**Never change for a design task:** DTOs, models, interfaces, enums, API contracts, services, repositories, endpoints, payloads, data access, business rules, calculations, validation, cart/payment/order behavior, auth/authorization, tokens/sessions, guards, routes, route metadata, redirects, navigation behavior, data bindings, service calls, event meanings, state transitions, or existing functional controls.

Preserve search, sorting, pagination, filters, variant selection, forms, upload, cart, payment, dialogs, menus, loading/error/success/empty states, and all workflows. If a design requires a prohibited change or the boundary is unclear, stop and ask for separate explicit approval.

## 15. Required AI workflow for every future UI/UX task

### Before planning
- [ ] Read `AI_RULES.md`, `AGENTS.md`, and this reference.
- [ ] Confirm repository is `PerfumeStore-Redesign`; never modify original `GhorabTech`.
- [ ] Inspect current branch/status when relevant and preserve uncommitted work.
- [ ] Identify exact page, route, parent layout, components, templates, styles, global partials, assets, and all shared usages.
- [ ] Trace bindings, inputs/outputs, events, routes, service calls, and states that must remain unchanged.
- [ ] Identify Arabic/English direction and desktop/tablet/mobile requirements.
- [ ] Separate verified facts, observations, assumptions, and decisions requiring user confirmation.

### Plan and approval
- [ ] List every exact file to create/modify/delete/move/rename.
- [ ] Describe each file's proposed visual change.
- [ ] Explain expected result, reuse impact, risks, and compatibility.
- [ ] Explain functional, responsive, RTL/LTR, and visual verification.
- [ ] Wait for explicit approval before every file change, dependency change, generated file, or state-changing command.
- [ ] If scope expands, stop and request new approval.

### After approval
- [ ] Change only approved files and presentation-only scope.
- [ ] Preserve bindings, inputs/outputs, signatures, event meanings, service calls, routes, and control flow.
- [ ] Inspect full diff for accidental behavior/data changes.
- [ ] Run appropriate authorized build/tests/lint; report exact commands and outcomes.
- [ ] Verify desktop/tablet/mobile and RTL/LTR as relevant.
- [ ] Report changed files, checks, limitations, and remaining issues accurately.
- [ ] Do not commit, push, create/merge PRs, or deploy unless the user explicitly asks for that action.

## 16. Per-page analysis template

Before proposing a page redesign, document:
1. Page and exact route.
2. Parent layout and shared shell.
3. Component hierarchy.
4. Exact HTML, SCSS/CSS, TS, global partials, and asset paths.
5. Existing dynamic data presentation (describe only).
6. Functional controls/events/states to preserve.
7. Current visual hierarchy, spacing, typography, colors, and imagery.
8. Desktop/tablet/mobile behavior.
9. RTL/LTR behavior.
10. Shared component/style impact on other pages.
11. Proposed visual opportunities, separated from verified facts.
12. Risks and verification plan.

**Final instruction:** Use this document as the starting map, not as permission to redesign the entire application. Analyze actual current source for the requested scope, obey the approval gate, and preserve all behavior outside the approved presentation-only changes.
