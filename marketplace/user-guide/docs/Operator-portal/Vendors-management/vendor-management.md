# Vendor Management

Operators can manage vendor information from:

* [Operator portal.](vendor-management.md#manage-vendor-from-operator-portal)
* [Vendor portal.](vendor-management.md#log-in-to-vendor-portal-on-vendor-behalf)

If you have updated the Marketplace Vendor module, [check the vendor roles](vendor-management.md#check-vendor-roles-after-update).


## Manage vendor from Operator portal

To manage a vendor from the Operator portal:

1. Click **Vendor** in the main menu.
1. In the next blade, select a vendor you need to edit.
1. In the next blade, edit the desired information.

    ![Vendor info](media/vendor-fields.png){: style="display: block; margin: 0 auto;" width="400"}
    
    !!! note
        When configuring the approval policy, select:
        
        * **By operator** if you want to manually review and approve vendors registration to ensure they meet specific standards. 
        * **Auto** if you trust the vendor's compliance and quality and want to reduce the administrative burden on operators.
    
    
    <br><br>
    In the widget section, you can:

    ![Widgets](media/vendor-widgets.png)

1. Click **Save** in the toolbar to save changes.

Your modifications have been saved.

## Check vendor roles after update

Marketplace Vendor module 3.1003.0 changes the permissions of vendor users. After you update the module:

1. Check the employees of each vendor. They can have only the **Vendor Owner**, **Vendor Admin**, and **Vendor Agent** [roles](../../Vendor-portal/my-store.md#employee-roles).
1. If you customized the permissions of the vendor roles, check that they still include the required ones: **seller:order:edit** to edit orders and change their status, **seller:orders:shipments** to manage shipments, and **seller:users:manage** to manage employees.
1. Check that the accounts of the integrations that use the vendor API have the permissions they need.

When a vendor updates an order, only the quantity and price of the order items and the shipments are saved.

## Log in to Vendor portal on vendor behalf

Operators can access the Vendor portal on behalf of any registered vendor, allowing them to manage vendor-specific settings, troubleshoot issues, and provide direct support without needing the vendor's login credentials. This feature ensures seamless administrative assistance and enhances the overall efficiency of vendor management.

To log in to the Vendor portal on Vendor behalf:

1. Click **Vendor** in the main menu.
1. In the next blade, select a vendor you need to edit.
1. In the next blade, click **Open Vendor portal** in the toolbar.

The Vendor portal opens in a new window. Here you can also switch between Vendors without having to return to the Operator portal:

![Login on behalf](media/switch-between-vendors.gif){: style="display: block; margin: 0 auto;" }

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../vendor-onboarding">← Vendor onboarding</a>
    <a href="../../registration-requests">Registration requests →</a>
</div>
