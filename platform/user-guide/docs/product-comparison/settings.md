# Install and Configure Product Comparison

Install the Product Comparison module the same way as [other modules](/platform/user-guide/latest/modules-installation).

## Prerequisites

Before configuring the module, make sure you have:

* [Virto Commerce Platform, version 3.1078.0 or higher.](https://github.com/VirtoCommerce/vc-platform/releases/tag/3.1078.0)
* [Product Comparison module, version 3.1000.0 or higher.](https://github.com/VirtoCommerce/vc-module-product-comparison/releases/tag/3.1000.0)
* [Frontend, version 2.63.0 or higher](https://github.com/VirtoCommerce/vc-frontend/releases/tag/2.63.0), with [Module Federation](/storefront/developer-guide/latest/modules-architecture/module-federation) turned on. The ingress or proxy must route `/modules` on the Frontend address to the Platform.

The module also requires the following modules:

| Module | Minimum version |
| --- | --- |
| Catalog | 3.1048.0 |
| Core | 3.1012.0 |
| Customer | 3.1028.0 |
| Store | 3.1009.0 |
| xAPI | 3.1028.0 |
| xCart | 3.1042.0 |
| xCatalog | 3.1023.0 |
| xFrontend | 3.1005.0 |

!!! warning
    Install the module before you upgrade the Frontend to version 2.63.0. Starting with this version, the Frontend has no built-in product comparison. The theme settings `product_compare_enabled` and `product_compare_limit` are no longer read, and their values are not transferred. If you changed them, set the [store settings](#store-settings) instead.

## Store settings

To configure product comparison for a store:

1. Click **Stores** in the main menu.
1. In the next blade, select your store.
1. In the next blade, click the **Settings** widget.
1. In the search field of the next blade, type **Product Comparison** to find the settings related to the module.
1. Configure the following settings:

    | Setting | Description | Default |
    | --- | --- | --- |
    | **Enable product comparison** | Shows the compare buttons, links, and page on the Frontend. When it is off, the store has no product comparison. | On |
    | **Products per category** | Sets how many products a customer can compare in one category. | 5 |
    | **Allow guests to compare** | Lets guests compare products. When it is off, guests are asked to sign in when they add a product. | On |

    The image below shows the settings in [Admin Shell](../admin-shell/overview.md):

    ![Product Comparison store settings](media/store-settings.png){: style="display: block; margin: 0 auto;" }

1. Save the changes.

Customers see the changes after they reload the page.

!!! note
    If you lower **Products per category**, products over the new limit stay in the lists but are not shown. The customer cannot add more products to the category until they remove enough of them.

## Cleanup settings

A daily job deletes guest lists that have not changed for 48 hours, lists of deleted users, and lists for organizations a user has left. To change its settings:

1. Click **Settings** in the main menu.
1. In the search field of the next blade, type **Product Comparison** to find the settings related to the module.
1. Configure the following settings:

    | Setting | Description | Default |
    | --- | --- | --- |
    | **Clean up compare lists** | Runs the cleanup job. | On |
    | **Cleanup schedule** | Sets the job schedule as a cron expression. | `0 2 * * *` (daily at 02:00) |
    | **Guest list lifetime, hours** | Sets how many hours after its last change a guest list is deleted. | 48 |

1. Click **Save** in the toolbar.

Your modifications have been applied.

!!! note
    If the Platform runs on several instances, configure Redis for it. Without Redis, an instance can show an outdated list until its cache expires.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Product Comparison module overview</a>
    <a href="../../product-snapshot/overview">Product Snapshot module overview →</a>
</div>
