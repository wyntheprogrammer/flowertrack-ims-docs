# UI/UX Guidelines

## Current application and design baseline — 2026-12-28

This document combines current design rules with dated UI decisions retained as project history. The dated sections below record what was approved or pending at that time; their old “Next”, “deferred”, “not implemented”, or “pending” statements are not the current application status unless they are repeated in the current references.

- The Supplier/Admin operational modules and Client storefront have progressed beyond the original UI-only prototype stage. Check [Modules](MODULES.md) for the current route/module map and [Development Progress](DEVELOPMENT_PROGRESS.md) for implementation status.
- The Client storefront is present in the application. Do not treat old notes saying that the separate Client panel is deferred as current.
- Use the approved Flower Management page as the Supplier module visual reference, with separate Blade, CSS, and JavaScript files where page-specific styling or interactions are needed.
- Preserve the established green botanical design direction, shared layout, Bootstrap-based styling, and Bootstrap Icons. Do not introduce a competing UI framework or revive removed filters/actions without a new owner decision.
- Current known browser-acceptance and integration gaps are tracked in [Development Plan](DEVELOPMENT_PLAN.md); visual approval or the presence of a route is not by itself proof of complete end-to-end acceptance.
- Historical prototype descriptions of harvest/expiry fields, sample-only behavior, or unimplemented modules must not override the current schema and code.


## Shared loading and page layout

- Use the shared flower popup in `resources/views/components/loading.blade.php`, `resources/css/loading.css` and `resources/js/loading.js`. Pair each job with its own handle. Change its label with `updateLoading` and release it in `finally`. Fast requests under about 200 ms normally finish without a popup.
- Automatic and manual prediction refreshes use the same centered popup. Keep the tab open. Show progress there and use toasts for failures or manual completion. Do not restore the old training banners, method paragraph or separate corner indicator for predictions.
- Keep module titles, page controls, meaningful dates, missing-forecast alerts, validation and recovery actions. Omit repeated instructions and dashboard coverage footers. Page ranges remain accessible to screen readers. Reports keep definitions on the selector and in applicable exports.
- The flower chart uses **Average Daily Spoilage** and **Estimated Daily**, **Weekly**, **Monthly** or **Yearly Spoilage** with period-specific descriptions. Batch risk stays in the existing Risk Level column.

## Current transaction feedback

Show one top-right notification for a transaction result. Use tinted green for success, blue for information, amber for warnings and red for errors. Success and information last five seconds. Warnings and errors last eight. The countdown pauses on hover or focus. The close button dismisses immediately. Preserve all validation messages and input values without repeating the alert inside the modal. Keep progress, empty states and recovery actions visible where needed.

The staff login uses the existing logo, email, password toggle and sign-in button. Account portraits use small circles to the left of names in management tables and the sidebar. Inventory Overview switches units without a page reload.

## Historical UI checkpoints

## Approved Dashboard spoilage alerts - 2026-11-18

- Wyn approved the current-only High/Critical risk integration, the reference-image redesign of only the alerts section, and removal of the redundant Dashboard Refresh button and visible Updated timestamp.
- Dashboard reads reuse the existing prediction input fingerprint and current-day cache checks. Stale, missing, insufficient-data, unsupported or invalid forecasts are excluded from alert counts; they are not treated as low risk. Reading the Dashboard does not run Python or save forecasts.
- The card uses existing fonts and Bootstrap Icons, an outlined green View predictions button, dynamic Critical/High counts and forecast range, and up to five highest-risk rows. Flower appears above batch code; estimated percentage appears above the quantity in Stem/Bouquet units, with a proportional decorative bar. Missing-forecast notice and compact coverage footer appear only when relevant.
- Existing eligibility, risk ordering, five-row limit, authorization, and units remain. All View/Review links use the existing authorized Spoilage Prediction route; there is no invented batch deep-link or unsupported action. Notification counts include all current High/Critical batches, not just the five displayed.
- Surrounding dashboard charts, summary cards, navigation and existing login/logout observation catch-up are preserved. Backend generatedAt remains in the data response; only the visible Updated line and manual page-refresh control were removed.
- Verification: Full regression: **142 passed / 1,857 assertions**; Dashboard suite: **14 passed / 227 assertions**. Production build, Pint and whitespace checks passed. Existing unresolved image-reference and large-chunk build warnings remain. Headless Chrome desktop and true 390px mobile emulation used isolated backend fixtures; mobile page width remained 390px with the table scrolling inside the card. No production stock fixtures were inserted, and these visual checks do not establish every real Python/MySQL browser flow.
- Application checkpoint: [`1181d06`](https://github.com/wyntheprogrammer/flowertrack-ims/commit/1181d067e99e65a47acb7da590a86035b71154e2) (verified on main).
- Historical next-step note at this checkpoint: remaining browser acceptance, export/mobile checks, real-data evaluation, and deployment readiness. Check the current Development Plan before treating any of these as outstanding.

**Historical checkpoint date:** 2026-11-18



## Client Management controls — owner decision 2026-11-03

- Remove Account Status, Registered From, Registered To and Reset controls from Client Management.
- Keep Show Entries, compact search by Client ID/name/email, native DataTables column sorting and pagination.
- Remove obsolete Blade markup, CSS selectors, JavaScript event bindings and date/status filtering logic together. Never reference removed element IDs.
- For upcoming Supplier module UI drafts, use this compact toolbar by default. Do not add extra filter rows automatically; ask for module-specific confirmation before introducing them. Previously documented Reports/Audit and other specialized filter requirements remain recorded for review when those modules are built.
- This decision supersedes the earlier Client status/registration-date filter requirement. Client account status and registration date remain record/profile fields; status editing and activation/deactivation remain available.
- Client UI is under revision, not yet owner-approved as a completed module. Application changes, build and push are not verified by this documentation update.
## Spoilage Prediction UI — owner-approved 2026-11-03

- Owner approved the screen after typography was matched to Flower Management.
- Four summary cards: monitored batches, Low, Medium and combined High/Critical risk.
- Card-contained heading, compact Show Entries/search, native DataTables column sorting (risk severity order), pagination and table-only horizontal scrolling.
- View-only assessment modal shows batch/flower information, remaining stems, receiving/harvest/optional freshness dates, sample assessment date, indicators and recommended actions.
- Typography reference: title 25px, description 13px, table headers 11px, body/name 12px, code and risk badges 10px, search/select 12px, results info 11px and pagination 12px. Controls are 40px high; desktop action buttons 32px; modal title 19px.
- Fixed sample assessment date: 2026-11-03. Risk levels are explicit sample values, not computed predictions. No trained ML model, confidence score or accuracy claim.
- No stock deduction or batch-status mutation. Confirmed spoilage remains an Inventory Stock-Out with required remarks; a passed freshness date does not establish spoilage.
- Files: `resources/views/supplier/spoilage-prediction.blade.php`, `resources/css/supplier/spoilage-prediction.css`, `resources/js/supplier/spoilage-prediction.js`; CSS/JS imports in `resources/css/app.css` and `resources/js/app.js`.
- Replace the spoilage placeholder with an explicit view route, keeping `/supplier/spoilage-prediction` and `supplier.spoilage-prediction`.
- Validation: owner approved the local appearance. No independent browser run, current production build or application commit/push was verified for this module.
- Historical next-step note at this checkpoint: build/check and publish the Spoilage Prediction UI, then continue Supplier UI work. The later application baseline supersedes the statement that the Client storefront is deferred.
## 1. Overall design direction

- Platform: web application.
- Target: desktop-first and responsive.
- Build the UI first and complete/review it before backend development.
- Supplier/Admin and Client must have clearly different user experiences.
- Aim for a polished, professional, usable commercial product.
- Prioritize clarity, hierarchy, consistency, and readability over decoration.

## 2. Supplier/Admin Panel

- Management-oriented interface.
- Follow the owner-provided module order in `MODULES.md`.
- Use clear navigation, data tables, filters, forms, status indicators, and dashboard visualizations where relevant.
- Each module screen must be designed and reviewed individually.
- Follow the approved visual direction and design prompt in `SUPPLIER_UI_DESIGN_REFERENCE.md`.
- Use a distinctive, polished floral/botanical identity while keeping the interface practical and readable.
- Do not copy the reference shop's name, logo, business identity, or sample content.
- The reference screenshot is not the official FlowerTrack IMS logo. If the owner supplies the official logo separately, use it as the primary brand reference and do not alter it.

## 3. Client Panel

- Ecommerce / online flower shop experience.
- Distinct from the Supplier/Admin management interface.
- Product browsing and shopping should be intuitive.
- Product cards, catalog filters, cart, order views, and tracking should be designed as relevant.
- Exact storefront style and checkout details remain to be decided.

## 4. Styling technology rules

| Tool | Intended use |
|---|---|
| Bootstrap | Primary UI components, grid, utilities, and responsive behavior |
| Flexbox | Custom alignment and layout |
| Custom CSS | Colors, font sizes, spacing, dimensions, typography, and visual details |
| HTML | Semantic page structure |
| JavaScript | Interactive behavior |

Bootstrap is the primary UI framework preference. Do not add Tailwind or another competing UI framework without discussing the reason first. Use Bootstrap Icons as the standard icon library for interface icons across both Supplier/Admin and Client panels.


## 5. Iconography

- Use **Bootstrap Icons** for interface icons throughout the application, including sidebars, navbars, dashboard summary cards, panel headings, quick actions, and activity indicators.
- Install and load the `bootstrap-icons` npm package through the Vite CSS pipeline using `@import 'bootstrap-icons/font/bootstrap-icons.css';` in `resources/css/app.css`.
- Use Bootstrap Icons markup such as `<i class="bi bi-house-door"></i>`, keeping the icon inside the existing wrapper element when one is used for layout/styling.
- Avoid Unicode symbols and emoji as replacements for interface icons.
- Product imagery is different: flower emoji or images may be used as product illustrations/content where appropriate, such as the Top Selling Products list.

## 6. Design system to establish during UI Foundation

- Brand color tokens informed by the official FlowerTrack logo when available.
- Neutral/background/surface colors.
- Typography family and type scale.
- Spacing scale.
- Border, radius, and shadow rules.
- Button variants and sizes.
- Form controls and validation states.
- Table styles and empty/loading/error states.
- Responsive breakpoints and navigation behavior.
- Reusable layout and component patterns.
- Consistent chart, status, and data-visualization treatments.

## 7. Supplier Side reference image and prompt

The owner has approved the uploaded flower-shop dashboard screenshot and supplied design prompt as a **visual reference for the Supplier Side**. This newer approval supersedes the earlier exclusion.

- Refer to `SUPPLIER_UI_DESIGN_REFERENCE.md` for the image, prompt requirements, visual cues, brand safeguards, and application scope.
- Use the image as inspiration for the botanical atmosphere, green/dark navigation, light content surfaces, floral imagery, dashboard hierarchy, and professional finish.
- Aim for an original FlowerTrack IMS interface, not a pixel-for-pixel recreation.
- The screenshot's shop name and logo are not FlowerTrack IMS branding.
- If the official FlowerTrack logo is supplied separately, analyze its colors and personality to establish the primary brand palette. Do not redesign, distort, or change that logo.
- When a task specifically requests a UI image, the supplied prompt calls for one complete high-fidelity image, without variants or accompanying explanation.
- This reference does not change the Client Panel direction, module order, or any operational business rule.

## 8. UI completion criteria

A UI phase is complete only when:
- All planned screens for that phase have been created.
- Navigation between screens is coherent.
- Responsive behavior has been checked.
- Reusable elements are consistent.
- Empty, loading, validation, and error states are considered where relevant.
- The owner has reviewed and approved the visual direction.
- Progress and relevant design decisions are documented with a date.


## 9. Frontend file organization

Keep page structure, styling, and browser behavior separated for maintainability as Supplier modules grow.

For a module with its own styles and interactions, use separate files following this pattern:

```text
resources/
├── css/
│   ├── app.css
│   └── supplier/
│       └── flowers.css
├── js/
│   ├── app.js
│   └── supplier/
│       └── flowers.js
└── views/
    └── supplier/
        └── flowers.blade.php
```

- Blade files contain the page's semantic markup and Laravel Blade directives.
- Module CSS contains page-specific presentation rules.
- Module JavaScript contains page-specific interactions and behavior.
- Keep `app.css` and `app.js` for shared/global styles, imports, and initialization; do not put every module's page-specific code into these entry files.
- Load assets through Vite according to the project's established Laravel/Vite setup.
- Reuse shared styles and scripts where appropriate. Do not create empty or unnecessary module files when a page has no module-specific styling or interaction.
- Follow this pattern for Flower Management and subsequent Supplier modules as applicable.


## Approved module UI reference — Flower Management (2026-11-03)

The owner approved Flower Management UI and explicitly selected it as the visual reference for the next Supplier/Admin modules. Preserve the approved dashboard and shared shell; use Flower Management for module-page cards, toolbars, tables and dialogs.

- Put the module heading, short description and primary action inside the card header.
- Use a compact toolbar with Show Entries on the left and a compact search field on the right, separated by space; stack controls on narrow screens.
- Keep the approved colors, typography, button/icon treatment, card borders/radii, spacing, row density, status badges, modal forms and footer/pagination styling consistent.
- Use DataTables native sortable column headers. Actions is unsortable; do not add a separate Sort dropdown.
- Keep header labels aligned with their body values. The accepted Flower table uses left-aligned Flower Details/Category and centered Minimum Stock/Status/Actions.
- Keep Flower Details proportional to the other columns rather than allowing it to consume the remaining table width. The Flower-specific approved widths are 30% / 22% / 18% / 14% / 16%, with a fixed-layout table and horizontal scrolling when needed. Adapt widths to each future module's actual data.
- Flower Management has no duplicate Flower Catalog heading, record-count badge, category/status toolbar filters or separate sort dropdown in the approved UI.
- Adapt fields, columns and actions to each module's scope. Default to Show Entries, compact search, native sorting and pagination; confirm additional filters before adding them.
- Keep Blade, CSS and JavaScript separate. Consolidate component styles rather than appending repeated conflicting overrides.
- Review each subsequent module with the owner and follow the documentation/build/commit/push/verification cycle before proceeding.

Reference application files: `resources/views/supplier/flowers.blade.php`, `resources/css/supplier/flowers.css`, and `resources/js/supplier/flowers.js`. The owner approved the local Flower UI; its application commit `3f580e5` was subsequently verified on GitHub.


## Inventory Management UI — owner-approved (2026-11-03)

The owner approved the Inventory Management UI after reviewing its screens and the meanings of its stock fields. Keep the approved Flower Management visual pattern for this and later Supplier modules.

### Approved prototype screens and interactions

- Overview cards for On-Hand, Reserved, Available and Stock Alerts.
- Inventory List and Inventory History tabs with compact Show Entries/search controls, native DataTables header sorting and pagination; Actions remains unsortable.
- Stock-In modal with generated Batch Number, flower, quantity/unit conversion to Stems, Date Received, required Harvest Date, optional freshness/expiry date and Remarks.
- Stock-Out modal with FIFO allocation preview, automatic multi-batch splitting, insufficient-stock prevention, spoilage remarks and an authorized batch-override prototype.
- Customer-order Stock-Out sample flow honors Delivered for Delivery and Ready for Pickup for Pickup, issues the full quantity and prevents repeating the same sample order Stock-Out.
- Batch Details with quantities, dates, statuses and movement history; its Receipt edit action opens Edit Stock-In.
- Per-flower Bunch/Bundle/Box conversion settings; Stem remains the base unit and existing batch conversion snapshots are preserved.
- Separate `resources/views/supplier/inventory.blade.php`, `resources/css/supplier/inventory.css` and `resources/js/supplier/inventory.js`; assets use the existing app imports/Vite pipeline, with the Inventory route and sidebar link.

### Stock terminology and ownership clarified

| Term | Meaning |
| --- | --- |
| On-Hand | Physical stock remaining in usable batches, including reserved quantities |
| Reserved | Stock held for confirmed orders and not yet stocked out |
| Available | On-Hand minus Reserved |
| Initial | Recorded quantity received into a batch; corrected when its Stock-In is corrected |
| Remaining | Batch quantity after actual Stock-Out; reservations alone do not reduce it |
| Receipt action | Edits the Stock-In that created the batch; not a payment receipt |
| Minimum Stock | Configured in Flower Management; Inventory displays/uses it for low-stock monitoring |

Stock-In correction requires explanatory Remarks. The prototype prevents reducing a receipt below quantities already issued or reducing on-hand stock below existing reservations. No separate reversal or physical-count/stock-adjustment screen was added.

### Implementation and next task

This approval covers the local UI prototype. Sample data is held separately from Flower Management and resets on refresh; common persisted flower/minimum-stock values, authorization and server-side transaction rules remain for backend integration. The documentation update does not claim a successful Inventory application push. Verify that build/commit/push before starting Batch Management UI.


## Batch Management UI — owner-approved (2026-11-03)

- Owner approved the Batch Management local UI using Flower Management as the visual reference.
- Approved Available / Partially Used / Depleted / Spoiled overview cards, batch listing, freshness warnings, details/history and metadata-only editing.
- Retained compact Show Entries and search controls, native DataTables header sorting and pagination; Actions is unsortable.
- Removed the Flower, Status, Received From/To and Reset filter row.
- Horizontal scrolling belongs to the table only. Keep the card header, overview, toolbar, results text and pagination outside the horizontal scroller.
- Removed the separate Mark as Spoiled action. Inventory spoilage Stock-Out owns the future integrated status update; see the updated workflow below.
- Metadata editing cannot change initial/remaining quantities, linked flower, receiving records or inventory movements.
- Source files: `resources/views/supplier/batches.blade.php`, `resources/css/supplier/batches.css`, `resources/js/supplier/batches.js`; app CSS/JS imports, route and sidebar provide integration.
- Sample data is temporary and separate from Inventory. The three-day approaching-freshness window is a UI demonstration setting, not a finalized business or ML threshold.
- JavaScript syntax and isolated batch-rule checks passed. The owner approved the local UI; the final local build/full browser checks and application push were not independently confirmed here.
- Historical next-step note at this checkpoint: verify the Batch Management UI publication and continue the original Supplier UI sequence. The Client storefront has since been implemented; see the current Modules and Development Progress references.

### Updated — spoilage workflow and Batch controls (2026-11-03)

This owner-approved change supersedes the earlier separate manual Mark as Spoiled action in Batch Management.

- The user records a Stock-Out with purpose Spoilage and required explanatory remarks in Inventory Management.
- For partial spoilage, deduct only the spoiled quantity; retain the usable remainder and its quantity-derived batch status.
- When a spoilage Stock-Out consumes a batch's entire remaining quantity, the backend transaction must also set that batch's status to Spoiled, without a second stock deduction.
- A batch depleted by ordinary consumption remains Depleted; a passed freshness date or ML prediction does not mark it Spoiled.
- Batch Management displays the resulting status and supports viewing/history and metadata editing. It has no separate Mark as Spoiled button.
- Keep depleted/spoiled batches and their transaction history.
- Batch listing uses search, Show Entries, native column sorting and pagination. Flower/status/received-date filter controls were removed from the approved UI.
- These cross-module status updates are the agreed backend behavior; current separate sample-data prototypes do not implement shared persistence.
