# Manage Payment Methods

To view the available payment methods:

1. Click **Stores** in the main menu.
1. In the next blade, select the required store.
1. In the next **Store details** blade, click the **Payment methods** widget.
1. The next blade displays the list of available payment methods. 

![View payment methods](media/view-payment-methods.png)

![Read more](media/readmore.png){: width="20"} [Manage Authorize.net payment method](../authorize-net/manage-authorize-net-module.md)

![Read more](media/readmore.png){: width="20"} [Manage CyberSource payment method](../cybersource/manage-cybersource.md)

![Read more](media/readmore.png){: width="20"} [Manage Datatrans payment method](../datatrans/manage-datatrans.md)

![Read more](media/readmore.png){: width="20"} [Manage Skyflow payment method](../skyflow/manage-skyflow-module.md)

![Read more](media/readmore.png){: width="20"} [Manage Loyalty programs](../loyalty/enable-and-configure-loyalty-programs.md)

## Permissions

Starting with Payment module 3.1015.0, payment methods have their own permissions, separate from the store permissions:

| Permission       | Allows                                                 |
| ---------------- | ------------------------------------------------------ |
| `payment:read`   | View payment methods.                                  |
| `payment:update` | Create and update payment methods and their settings.  |

You can grant each permission for all stores or only for selected stores. This lets an administrator delegate payment configuration per store. To limit a permission to specific stores:

1. Open the role in **Security** and click the **payment:read** or **payment:update** permission.
1. In the next blade, click **Only for selected stores**.
1. Select the stores.
1. In both blades, click **OK** to save the changes.

A user whose permissions cover only some stores can view and save the payment methods of those stores only.

!!! warning "After upgrading"
    Non-administrator roles that view or edit payment methods need `payment:read` and `payment:update`. Without `payment:read`, the user still sees the **Payment methods** widget on the store blade, but it opens an empty list. The **Save** button of a payment method now requires `payment:update` instead of `store:update`. Administrators are not affected.

![Read more](media/readmore.png){: width="20"} [Roles and permissions](../security/roles-and-permissions.md)


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Payment module overview</a>
    <a href="../settings">Settings →</a>
</div>