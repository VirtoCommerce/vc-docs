# Upgrade Notes

This page lists what to change in a customized Frontend (a fork of [vc-frontend](https://github.com/VirtoCommerce/vc-frontend)) when you upgrade to versions 2.61.0 to 2.66.0. For later versions, see the breaking changes in the [GitHub releases](https://github.com/VirtoCommerce/vc-frontend/releases).

If you skip a version, apply the notes of every version in between.

## Version 2.66.0

This version replaces the built-in home page, the orders page, and the product configurator, and changes the dark presets and product cards.

Before you upgrade the Frontend, update these modules. The orders page and the configurator request fields that earlier versions do not have:

| Module | Minimum version |
| --- | --- |
| xOrder | 3.1022.0 |
| xCart | 3.1055.0 |

### Home page

The built-in home page is now a demo page, **client-app/pages/demo-home.vue**. It shows categories and products from your catalog, but its other texts and figures are samples. A home page published in the page designer still replaces the built-in one.

If you use the built-in home page, do one of the following:

* To keep the previous page, open **client-app/pages/matcher/internal.vue** and point `"/"` back to the old file:

    ```ts title="client-app/pages/matcher/internal.vue"
    "/": defineAsyncComponent(() => import("@/pages/home.vue")),
    ```

* To use the new page, replace the sample texts in the locale keys `pages.demo_home.*`.

### Dark presets

In all stock dark presets except Paprika, `color_additional_950` is now black. It was a light color before. `color_additional_50` is now the color of raised panels. Text that uses `additional-950` becomes black on a dark background. Use `neutral-950` instead.

### Orders page

The [orders page](/storefront/user-guide/latest/account/orders) shows a new list, and the choice between all orders and own orders is in the account menu.

* If you have your own **menu.json**, add `"id": "orders"` to the **Orders** item in `header.mobile.purchasing`. Otherwise, mobile users cannot switch between all orders and their own.
* **orders.vue** no longer renders `OrdersTable`. The classes `.orders__table` and `.orders__scope-tabs` are removed.
* The status filters are now chips above the list. The classes `orders-filter__facets`, `orders-filter__status*`, and `mobile-orders-filter__status*` are removed. Use `orders-filter-chips*`.
* Search by product name and SKU uses the orders index. To find orders placed before the upgrade, [rebuild the index](/platform/user-guide/latest/catalog/managing-search-index) of the **CustomerOrder** document type.
* Dates in the `short` and `long` formats now follow the store language. Before, months were in English in most languages.

### Product configurator

| Before | Now |
| --- | --- |
| **option-product.vue**, **option-product-none.vue**, **option-none.vue** | **options-tiles.vue** and **options-list.vue** |
| Classes `option-product`, `option-product-none`, and `option-none` | `options-tiles` and `options-list` |
| `product-configuration__widgets`, `__title`, `__subtitle`, `__items`, and `__error` | `configuration-section` |

* The locale keys `required_no_selected` and `optional_no_selected` are removed.
* In end-to-end tests, `[data-test-id="section-subtitle"]` is removed. In sections with 10 or more products, find an option by `options-list-<product id>-option`.

### Catalog and product cards

* A category page loads 24 products instead of 16. The number of columns depends on the width of the list, not of the screen, so your column rules in `@media` no longer apply. Use `@container`.
* The product card no longer renders `VcProductVendor`. The manufacturer is above the name, in the `eyebrow` slot.
* The quick actions of the product card moved from the `media` slot to `actions`.
* The card shows two properties instead of three.
* `InStock` shows **In stock: N** instead of the number alone. To keep the number, pass `:text-enabled="false"`.
* The classes `vc-product-skeleton-list*` are renamed to `product-skeleton-list*`. The modifiers `wishlist-products-skeleton--mobile` and `wishlist-products-skeleton--desktop` are removed.
* `.category__heading` is now inside `.category__intro`.
* The filters open in a side panel on screens narrower than the `lg` breakpoint. Before, it was `md`.

### Renamed CSS classes

Pages, content blocks, and the mobile menu now use BEM classes. Rules in **_custom.scss** that select Tailwind utilities on these elements no longer match. The following names changed:

| Before | Now |
| --- | --- |
| `.sign-in` on the change password page | `.change-password` |
| `.call-to-action-block .text-50` | `.call-to-action-block__title` |
| `.block-subscribe-form .title` | `.block-subscribe-form__title` |
| `.block-subscribe-form .subtitle` | `.block-subscribe-form__subtitle` |
| `.block-subscribe-form .checkbox-text` | `.block-subscribe-form__agreement` |
| `.block-subscribe-form .checkbox-label` | `.block-subscribe-form__checkbox-label` |
| `.text-block .block-content` | `.text-block__content` |
| `.vc-slider__*` in the slider block | `.slider-block__*` |
| `.view-all-link` in the mobile menu | `.mobile-menu__view-all` |
| Keyframes `fadeIn` | `mobile-menu-fade-in` |

Builder.io content is now wrapped in `div.vp-builder-io`. In the soft design, the variables `--app-header-plate-*` are set on `.app-header` instead of `.app-header__sticky`.

### Style files

Expect merge conflicts if you edited these files:

* The soft design moved from **client-app/ui-kit/styles/designs/soft** to **client-app/designs/soft**. Move [your own design](customization/designs.md) the same way. `yarn check:designs` fails until you do.
* The styles of each UI kit component moved from its **.vue** file to **vc-&lt;name&gt;.scss** in the same folder. Lines with `v-bind` stay in the **.vue** file.

## Version 2.65.0

This version changes empty pages, the catalog toolbar, and the way the store logo is selected.

### Logo

The header and the footer now select the logo by the color behind it: `logo_inverted_image` on dark backgrounds, `logo_image` on light ones.

* If you replaced only `logo_image` in **client-app/config/settings_data.json**, replace `logo_inverted_image` too. Otherwise, the Virto Commerce logo appears on dark backgrounds.
* If you repaint the header or footer with your own rule, state the same color in `--app-logo-bg-color`:

    ```scss title="_custom.scss"
    .app-footer__top {
      background-color: #1a1a1a;
      --app-logo-bg-color: #1a1a1a;
    }
    ```

* The classes `.bottom-header__logo`, `.minimal-header__logo`, `.secure-header__logo`, and `.app-footer__logo` are now on a `span`. To style the image, use `.app-logo__image`.

### Empty states and error pages

`VcEmptyView` is redesigned, and the empty cart, error pages, and account lists use it.

* The classes `vc-empty-view__search-icon` and `vc-empty-view__error-illustration` are removed.
* The error, welcome, completed checkout, and empty cart pages no longer have the class `.vc-empty-page`.
* The texts moved to new locale keys that end with `empty_states.*`, and 40 old keys are removed, for example `pages.404.message` and `pages.account.orders.no_orders_message`. If you changed these texts, move your changes to the new keys.
* `h1` on the error pages is now the title, for example **Page not found**, and not the status code.
* `VcEmptyView` with the default size takes its width from the parent. In a parent that shrinks to its content, set `size` explicitly.

### Catalog toolbar

* Sorting is a group of tabs on screens from the `md` breakpoint, and a dropdown on smaller ones. To choose which sort orders appear as tabs, edit `hiddenInTabs` in `PRODUCT_SORTING_LIST`.
* In the toolbar, the stock, purchased before, and branch filters are `VcSwitch` components instead of `VcCheckbox`.
* The heading and the list are now inside `.category__heading` and `.category__listing`. The class `category__sort-label` and the locale key `pages.catalog.sort_by_label` are removed.
* If you override **category.vue** or the category pages, note that breadcrumbs moved to the `#breadcrumbs` slot of the listing component.
* **ui-kit/styles/dark/atoms/vc-switch.scss** is removed. An unchecked `VcSwitch` has the same border color in light and dark mode.

## Version 2.64.0

This version turns on Site Builder, regroups the header, and moves styles and presets into the UI kit.

### Site Builder

`site_builder_enabled` is now `true` in **client-app/config/settings_data.json**. The Frontend uses the store's Site Builder theme. Until the store has one, it uses the built-in templates as before.

* To move to Site Builder, follow [Switching from Page Builder](/platform/user-guide/latest/site-builder/switch-from-page-builder).
* To stay on Page Builder, or if you use neither, set `"site_builder_enabled": false` and rebuild the Frontend.

If you leave the setting on without the Site Builder module, pages still work, but every page load sends a theme request that fails with the HTTP status 400.

![Readmore](media/readmore.png){: width="25"} [Staying on Page Builder](/platform/user-guide/latest/site-builder/stay-on-page-builder)

### Header menus

On desktop, currency, language, and appearance are now in one menu, and the account sections are in another.

* If you have your own **menu.json**, add both menus to `header.desktop.main`. Otherwise, desktop users lose these controls, including **Sign in** and **Logout**:

    ```json title="menu.json"
    {
      "id": "preferences",
      "title": "shared.layout.header.preferences_menu.title",
      "priority": 120
    },
    {
      "id": "account",
      "title": "shared.layout.header.account_menu.title",
      "priority": 130
    }
    ```

* The stock `organizations` item now has the icon `briefcase-business` and the priority 140.
* The top header no longer has the language and currency selectors, the dark mode switch, the account button, and the **Sign up now** link.
* The locale keys `link_dashboard` and `account_menu_label` in `shared.layout.header.top_header` are removed.
* In end-to-end tests, open the menus with `[data-test-id="preferences-menu-button"]` and `[data-test-id="account-button"]`.

### Styles and presets

The UI kit now has its own styles. If you edited these files, move your changes to the new place:

| Before | Now |
| --- | --- |
| **client-app/assets/presets/&lt;name&gt;.json** (stock presets) | **client-app/ui-kit/presets** |
| **client-app/assets/styles/_ui-kit-tokens.scss**, **_dark-kit.scss** | **client-app/ui-kit/styles** |
| **client-app/assets/styles/dark** and **print**, folders **atoms**, **molecules**, and **organisms** | The same folders in **client-app/ui-kit/styles** |
| **client-app/assets/styles/vendors/_swiper-base.scss** | **client-app/ui-kit/styles/_swiper.scss** |

* Keep your own presets in **client-app/assets/presets**, and add them to `presets` and `darkPresets` in **index.ts** after the stock ones.
* If you load UI kit style files one by one, replace them with `@include meta.load-css("@/ui-kit/styles");`.
* Remove `<div id="popover-host">` from your **App.vue**. The UI kit adds it.
* In **tailwind.config.ts**, add your values under `theme.extend`. A key directly under `theme` replaces the whole scale of the UI kit.
* Rules in `@layer vc.design` now override all design styles. Use `vc.design.kit` for UI kit components and `vc.design.app` for the others.

### VcSelect

`VcSelect` is rebuilt and typed.

| Before | Now |
| --- | --- |
| `.vc-select__button` | `.vc-select-button` |
| `.vc-select__button-content` | `.vc-select-button__content` |
| `.vc-select__icon` | `.vc-select-button__icon` |
| `.vc-select__input` | `.vc-select-field` |
| `.vc-select__clear` | `.vc-select-field__clear` |
| `.vc-select__arrow` | `.vc-select-field__arrow` |

* The `change` event can now pass `undefined` when the value is cleared. Accept an optional argument in your handlers, or `yarn build` fails on types.
* `text-field` and `value-field` must be the name of a field of the items or a function that returns the value.
* A select with the `#selected` or `#placeholder` slot now follows `size`, which is `md` by default. To keep the previous height, pass `size="auto"`.

### Other components

* `VcVariantPicker` has the role `radio`, or `checkbox` in a group with multiple choice, instead of `button`. Update the tests that find it by role.
* `VcAlert`, `VcBadge`, and `VcChip` have lighter tonal backgrounds in light mode, and `VcAlert` also in dark mode. In light mode, the icons of the soft, outline, and tonal `VcAlert` are lighter too.
* A click on a new column in `VcTable` sorts it in ascending order first.
* **vc-footer.vue** is renamed to **app-footer.vue**. The link columns no longer collapse on mobile devices, and the classes `footer-links__arrow*` are removed.
* `getImageUrl` moved from `@/ui-kit/utilities` to `@/core/utilities`. Update your imports.
* The locale key `common.buttons.scroll_to_top` is now `ui_kit.buttons.scroll_to_top`.

## Version 2.63.0

This version moves product comparison to a separate module and changes the header, the UI kit boundaries, and page templates.

### Product comparison

Product comparison is no longer part of the Frontend. Without the Product Comparison module, the Frontend has no compare buttons, links, or page.

Before you upgrade the Frontend:

1. [Install the Product Comparison module](/platform/user-guide/latest/product-comparison/settings), version 3.1000.0 or higher.
1. Make sure `module_federation_enabled` is `true` in **client-app/config/settings_data.json**, and that your ingress or proxy routes `/modules` on the Frontend address to the Platform. The Frontend loads the comparison plugin from there.
1. Set the store settings `ProductComparison.Enabled` and `ProductComparison.MaxItems`. The values of the theme settings `product_compare_enabled` and `product_compare_limit` are not transferred.

In your code:

* Remove the use of **shared/compare**, the `CompareProducts` route, and the `compare` items in **menu.json**.
* Remove the use of `COMPARE_PRODUCTS_LOCAL_STORAGE`, `LOCAL_PRODUCT_CONFIGURATIONS_LOCAL_STORAGE`, `CONFIGURATION_URL_SEARCH_PARAM`, `LocalConfigurationType`, and `useGetCategories`.
* Replace the CSS class `product-price-block__add-to-compare` with `product-price-block__action`.
* Do not link to a product page with `?configuration=`. The page no longer reads this parameter.
* Remove the use of the locale keys `pages.compare.*`, `shared.compare.*`, and `shared.layout.header.menu.compare`.

Compare lists saved in customers' browsers before the upgrade are lost.

### OTP sign-in

The Frontend offers a one-time code when the store's `authenticationTypes` contain `OTP`. It no longer reads the `OtpSignIn.Enabled` store setting.

* Upgrade the [OTP module](/platform/user-guide/latest/otp/enabling-otp) to version 3.1003.0 or higher. OTP sign-in is then active in every store until you turn it off, unless the global **Enable OTP sign-in** setting was saved as off.
* Remove the use of `MODULE_ID_OTP` and `OTP_ENABLED_KEY` from **core/constants/modules.ts**.

### Organization switcher

The list of organizations moved from the account menu to its own control in the desktop header.

* If you have your own **menu.json**, add the `organizations` item to `header.desktop.main`. Otherwise, desktop users cannot switch organizations:

    ```json title="menu.json"
    {
      "id": "organizations",
      "title": "common.labels.organizations",
      "icon": "case",
      "priority": 110
    }
    ```

* If you have a custom header that renders `desktopMainMenuItems`, hide this item for users with one organization. Check `isMultiOrganization` from `useUser`.
* Replace **top-header-organizations.vue** with **organization-list.vue**, and the CSS class `.top-header-organizations` with `.organization-list`. The `__list` element is now `__scroll`, and `__radio` is removed.
* If you have your own locales, add the keys `shared.layout.header.top_header.search_organizations` and `shared.layout.header.organization_switcher.trigger_label`.
* In end-to-end tests, open the list with `[data-test-id="organizations-button"]`.

### Page frame and header

* `.main-layout__content` is removed. Select `#main-content`, or use the CSS variables `--vc-frame-header-offset-bottom`, `--vc-frame-footer-offset-top`, and `--vc-frame-main-min-height`.
* The footer is inside `.vc-frame__footer`, so the selector `.main-layout > footer` no longer matches.
* **header/vc-header.vue** is renamed to **header/app-header.vue**, and the component is `AppHeader`.
* The desktop and mobile headers use the BEM classes `.app-header` and `.mobile-header`. Rules in **_custom.scss** that select their utility classes, for example `.sticky.top-0` or `.h-14`, no longer match.
* The mobile header has `position: sticky` instead of `fixed`, and its placeholder `div` is removed.

### UI kit boundaries

The UI kit no longer depends on the rest of the Frontend, and `yarn build` checks this. The build fails in the following cases:

* Your code imports a UI kit file by its full path, for example `@/ui-kit/components/atoms/button/vc-button.vue`. This includes `import type`. Import from the UI kit indexes, for example `@/ui-kit/components`. In templates, `Vc*` components need no import.
* A UI kit component you edited imports `@/core`, `@/shared`, generated GraphQL types, `useThemeContext`, or `useNotifications`. Use the global `Vc*Type` types and `useUiKitOptions()` instead.
* Your code imports a package that is missing from **package.json**, for example `@intlify/core-base`.

If you edited **app-runner.ts**, keep the following calls when you merge:

* `setLogger(Logger)` at the start of the application.
* `app.use(uiKit, { image: { thumbnails }, notifications })`.

The build does not fail without them, but image thumbnails and the message shown after copying a value stop working, and UI kit messages go to the browser console.

### Page templates and Page Builder sections

* Replace the types `IPageTemplate` and `IPageContent` with `IThemePageDocument` and `IThemeItem` from `@/core/theme-snapshot`.
* In **config/product-default.json** and **config/product_b2c.json**, add a `type` to every block. In **product_b2c.json**, also add `"variationsLayout": "b2c"` to the `product-info` section.
* **plugins/builder-preview/block-mapping.ts** is removed. Import `getBuilderOrigin` from `@/core/theme-snapshot`, and replace `isPreviewMode` with `isDesignerPreview()`.
* Only registered section types are rendered. If you registered a section only with `app.component`, add it to `templateBlocks`. Add product blocks to `ProductBlocks`.
* If your code copies the styles of `<head>` as HTML, for example to a print window, take the palette from `getThemeVariablesCss()`.

### Component changes

* Clickable `VcTable` rows have the class `vc-table__row--clickable` instead of `cursor-pointer`.
* A selected `VcLineItem` has a colored leading edge instead of a tinted background. To change the color, set `--vc-line-item-selected-edge-color`.
* `cart-item-actions` no longer has the `selected` prop.

## Version 2.62.0

This version removes the old address composables and moves all styles to CSS cascade layers.

### Address composables

`useUserAddresses` and `useOrganizationAddresses`, and their GraphQL queries `getMyAddresses` and `getOrganizationAddresses`, are removed. They loaded all addresses at once.

| Removed | Use instead |
| --- | --- |
| `useUserAddresses` | `useCustomerAddresses` |
| `useOrganizationAddresses` | `useCurrentOrganizationAddresses` |

The new composables load addresses page by page and search on the server. Code that expects the full list of addresses must handle pages.

### Styles

The Frontend styles are now in CSS cascade layers and contain no `!important`. Check the look of your customized pages after the upgrade:

* Your styles outside the layers, for example in **_custom.scss**, now override all layered Frontend styles, even where they had lower specificity before. To compete by specificity, put the rule in `@layer vc.app { ... }`.
* Tailwind utilities on `Vc*` components now always apply. Before, the component's own styles sometimes won. Remove utilities that had no effect.
* In print, a `VcButton` with a display utility, for example `hidden md:inline-flex`, is printed. To hide it, add `print:hidden`.
* A `text-*` utility on `VcProductTitle` sets only the font size. Use `--vc-product-title-font-size` instead.
* `VcWidgetSkeleton` is now built from `VcWidget`. The class `vc-widget-skeleton--no-shadow` is removed, and `title`, `prepend-icon`, `append-icon`, and `collapsible` have no effect on it.
* `VcExpansionPanel` and `VcExpansionPanels` are deprecated. Use `VcWidget` with `collapsible`.
* `ProceedTo` and `PlaceOrder` have no outer margin. Add `class="mt-4"` where you use them.
* `.vc-line-item__price` is now a wrapper around `VcProductPrice`.
* The Frontend's print rules override its other layered styles in print. To change them, use **_custom.scss**.

The following style files changed:

| Before | Now |
| --- | --- |
| **_dark.scss** | **_dark-kit.scss** and **_dark-app.scss** |
| **print/atoms/vc-layout.scss** | Removed. Delete its import from your **_print.scss**. |

If you edited **tailwind.config.ts**, expect merge conflicts in `fontFamily`, `fontSize`, `boxShadow`, and `borderRadius`. Their values now come from CSS variables such as `--vc-radius-*` and `--vc-font-size-*`.

![Readmore](media/readmore.png){: width="25"} [Styles guide in the vc-frontend repository](https://github.com/VirtoCommerce/vc-frontend/blob/2.63.0/client-app/assets/styles/README.md)

### Account dashboard

Before you upgrade the Frontend, update the XFrontend module to version 3.1010.0 or higher. Without it, the dashboard figures and the saved layout do not load.

The dashboard with sample data is replaced by a dashboard with live data. If you use them in your code, keep your own copies of the following:

* The locale keys `last_orders_card`, `monthly_report_card`, `orders_status_card`, and `bulk_order_card` in `pages.account.dashboard`.
* The image **client-app/assets/images/spend-chart.svg**.

## Version 2.61.0

This version removes the built-in Sales Rep Hub. The hub and the buyers' **Sales reps** page now come only from the plugin of the Sales Rep module. The theme setting `sales_rep_builtin_enabled` is removed.

Before you upgrade the Frontend:

1. Install the [Sales Rep module](/platform/user-guide/latest/sales-rep/enabling-sales-rep), version 3.1014.0 to 3.1017.0. Versions 3.1018.0 and higher require the Frontend 2.62.0 or higher: the Frontend 2.61.0 skips their plugin, and the hub does not appear.
1. Make sure `module_federation_enabled` is `true` in **client-app/config/settings_data.json**. If you turned it off for version 2.60.0, turn it on again.
1. Route `/modules` on the Frontend address to the Platform in your ingress or proxy.

Without these steps, the Sales Rep Hub and the **Sales reps** page disappear after the upgrade.

![Readmore](media/readmore.png){: width="25"} [Module Federation](modules-architecture/module-federation.md)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../update">← Update</a>
    <a href="../customization/overview">Customization and development accelerators →</a>
</div>
