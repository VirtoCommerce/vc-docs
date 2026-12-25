# Map Users and Organizations

The procurement system identifies itself with an identity in the `Header/Sender/Credential/Identity` element of each cXML request. The Platform accepts a request only if this identity has an active mapping. There are two kinds of mapping:

| Mapping | Who shops | When to use |
| --- | --- | --- |
| User | All sessions and orders of the identity belong to one customer account. | The company buys under one shared account. |
| Organization | Each employee shops under their own account in the organization. | The company needs to see who bought what. |

The same identity can have both mappings. In this case, the user mapping is used.

## Map identity to user

The contact must have a customer account that is not an administrator. To map an identity to it:

1. Click **Contacts** in the main menu.
1. In the next blade, open the organization and select the contact.
1. In the contact blade, click the **Punchout user** widget.
1. In the **External identity** field, enter the identity that the procurement system sends.
1. If the contact has several accounts, select one in the **Account** field.
1. Turn on **Active**.
1. Click **Save** in the toolbar.

The widget shows the mapped identity. An identity can be used in only one user mapping.

## Map identity to organization

Organization mapping requires the **Punchout** module 3.1001.0 or higher. To map an identity to an organization:

1. Click **Contacts** in the main menu.
1. In the next blade, open the details of the organization.
1. Click the **Punchout organization** widget.

    ![Punchout organization widget](media/punchout-organization-widget.png){: style="display: block; margin: 0 auto;" }

1. In the **External identity** field, enter the identity that the procurement system sends.
1. Turn on **Active**.
1. Click **Save** in the toolbar.

    ![Punchout organization mapping in Admin Shell](media/punchout-organization-mapping.png){: style="display: block; margin: 0 auto;" }

An organization can have only one mapping.

### How employee is found

With an organization mapping, the Platform finds the employee by the email in the request. It takes the email of the contact with the `endUser` role, or of the first contact if there is no such role. If the contact has no email, the `UserEmail` extrinsic is used.

The email must belong to exactly one customer account that:

* Is not an administrator.
* Belongs to a contact who is a member of the mapped organization.
* Is not bound to another store.
* Is not locked out.

Otherwise, the request is rejected. The Platform does not create accounts automatically and does not search for them by username, so register the employees in the organization first.

During the punchout session, the employee works only in the mapped organization, even if they are a member of others.

## Stop or delete mapping

To stop accepting requests of an identity, open its mapping, turn off **Active**, and click **Save**. To remove the mapping, click **Delete** in the toolbar.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../configuring-punchout">← Configuring punchout</a>
    <a href="../managing-purchase-orders">Purchase orders →</a>
</div>
