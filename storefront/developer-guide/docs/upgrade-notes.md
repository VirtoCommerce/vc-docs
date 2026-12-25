# Upgrade Notes

This page lists what to change in a customized Frontend (a fork of [vc-frontend](https://github.com/VirtoCommerce/vc-frontend)) when you upgrade to versions 2.61.0, 2.62.0, and 2.63.0. For later versions, see the breaking changes in the [GitHub releases](https://github.com/VirtoCommerce/vc-frontend/releases).

If you skip a version, apply the notes of every version in between.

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
