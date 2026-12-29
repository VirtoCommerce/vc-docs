# Roles and Permissions

In Virto Commerce Platform, permissions are granted through roles. Virto Commerce offers pre-defined roles by default, which you can customize, or you can create new ones according to your needs.

Managing roles includes:

* [Understanding role scopes.](roles-and-permissions.md#role-scopes)
* [Creating new roles and assigning permissions.](roles-and-permissions.md#create-new-role-and-assign-permissions)
* [Editing roles.](roles-and-permissions.md#edit-roles)
* [Granting user management permissions.](roles-and-permissions.md#user-management-permissions)

## Role scopes

A member's effective permissions are the union of three role sources, re-evaluated each time they sign in:

* **Global roles** are assigned to the user account itself in the Security module.
* [Organization roles](../contacts/managing-organization-roles.md#assign-organization-level-role) are assigned to a whole organization and inherited by all its employees.
* [Membership roles](../contacts/managing-organization-roles.md#assign-membership-role) are assigned to one person within one organization.

In this article we are going to explore the global roles assigned via the Security module.

![Readmore](media/readmore.png){: width="25"} [Manage organization-scoped roles](../contacts/managing-organization-roles.md)

## Create new role and assign permissions

To create new roles and assign permissions to them:

1. Click **Security** in the main menu.
1. In the next blade, click **Roles** to open the **Roles** blade.
1. Click **Add** in the toolbar.

	![Path](media/roles-path.png){: style="display: block; margin: 0 auto;" }

1. Fill in the following fields:

	![New user](media/new-role-fields.png){: style="display: block; margin: 0 auto;" }

1. Click **Create** to save the changes.

The new role has been added to the list in the **Roles** blade.

## Edit roles

To edit a role:

1. Follow steps 1-2 from the instruction above.
1. Click the required role and edit it in the next blade: assign new permissions or delete the existing ones.
1. Click **Save** in the toolbar to save the changes.

The role has been modified.

## User management permissions

Starting with Platform 3.1111.0 (Stable 16: 3.1076.27), user and role management has its own permissions. You can let a team, for example support, assign only the roles you choose, and only to users of the account types you choose. The same team cannot change role permissions, account types or administrator accounts.

| Permission | Allows | Scopes |
| --- | --- | --- |
| `platform:security:roles:create` | Creating roles. | |
| `platform:security:roles:update` | Changing the name, description and permissions of a role. | |
| `platform:security:roles:delete` | Deleting roles. | |
| `platform:security:update:role` | Assigning roles to users and removing them. | **Only these roles**, **Only for users of these account types** |
| `platform:security:update:accounttype` | Changing the account type of a user and creating users of any account type. | |
| `platform:security:update:administrator` | Turning the administrator flag on or off, giving or taking the Administrator account type, and changing, locking, unlocking or deleting an administrator account. | |
| `platform:security:update:signInMethods` | Turning [sign-in methods](sign-in-methods.md) of a user on or off. Available from Platform 3.1123.0. | **Only for users of these account types** |
| `platform:security:update:signInKeys` | Sending a set-password link, unlinking SSO accounts and revoking passkeys of a user. Available from Platform 3.1123.0. | **Only for users of these account types** |
| `platform:security:update:credentials` | Setting a temporary password, creating a user with a password, changing the user name or email, adding an SSO account, and creating or replacing API keys of another user. Available from Platform 3.1123.0. | **Only for users of these account types** |

The existing `platform:security:create`, `platform:security:update` and `platform:security:delete` permissions still create, edit and delete users, but no longer cover the actions above. Administrators are not affected by these checks.

### Limit role assignment with scopes

The `platform:security:update:role` permission supports two scopes:

* **Only these roles**: the user can assign and remove only the selected roles.
* **Only for users of these account types**: the user can assign roles only to users of the selected account types, for example Customer.

Without a scope, the permission allows any role for any account type. When you set both scopes, both must match. For example, **Order Desk** in the first scope and **Customer** in the second allows assigning Order Desk to Customer accounts only.

![Scopes of the update role permission](media/update-role-scopes.png){: style="display: block; margin: 0 auto;" }

In Admin AngularJS 3.1104.0 and higher, a scope that is not selected reads **All (not limited)**:

![Scopes that do not limit the permission](media/role-scopes-not-limited.png){: style="display: block; margin: 0 auto;" }

In Admin Shell 3.1106.0 and higher, an empty scope reads **All roles** or **All account types**:

![Empty scopes in Admin Shell](media/role-scopes-admin-shell.png){: style="display: block; margin: 0 auto;" }

The list of permissions of the role shows the selected scopes, for example **Roles: Order Desk, Catalog Viewer · Account types: Customer**, or **not limited (applies to everything)**.

If a user has several roles with this permission, each role is checked on its own. Scopes from different roles are not combined.

### Set up a support role

To create a role that lets a support team manage customer accounts with a limited set of roles:

1. [Create a role](#create-new-role-and-assign-permissions), for example **Support**.
1. Assign the following permissions to the role:

    * `platform:security:access` and `platform:security:read` to open the **Security** module and view users.
    * `platform:security:create` and `platform:security:update` to create and edit users.
    * `platform:security:update:role` to assign roles.
    * `platform:security:update:credentials` to set temporary passwords and change user names and emails, starting with Platform 3.1123.0. Limit it to the **Customer** account type.

1. Click **platform:security:update:role. Assigned scopes**.
1. In **Only these roles**, select the roles that support can assign, for example **Order Desk** and **Catalog Viewer**.
1. In **Only for users of these account types**, select **Customer**.
1. Click **OK**, then **Save** in the toolbar.
1. [Assign the role](managing-users.md#assign-roles-to-users) to the support users.

The support users can now assign only the selected roles to Customer accounts. They cannot change the administrator switch or the account type, and cannot edit the role itself.

!!! note
    A new user gets the account type the creator selects only if the creator has `platform:security:update:accounttype` or a `platform:security:update:role` that allows that account type. Otherwise, the new user gets the default account type. Add the default account type to the scope, or grant `platform:security:update:accounttype`, to let support create users of both types.

### Accounts that cannot be managed

A user can change another account only if they could assign every role the account has, for that account's type. An administrator account requires `platform:security:update:administrator`. This keeps a support user from taking over an account with more access than they can grant, for example a security manager.

If an account cannot be managed, its fields are read-only, and a banner above the form explains which permission or role blocks the change. The **Save**, **Reset**, **Lock** and **Unlock** actions are unavailable.

![Account the user cannot manage](media/account-cannot-be-managed.png){: style="display: block; margin: 0 auto;" }

The same rule protects roles. A role that carries user management permissions can be assigned, removed or edited only by a user who holds those permissions at least as widely. Without the `platform:security:roles:update` permission, a role opens read-only.

!!! warning
    After the upgrade, custom roles, API keys and OAuth clients that assigned roles, changed account types, edited roles or changed administrator accounts with `platform:security:update`, `platform:security:create` or `platform:security:delete` get an HTTP 403 error. Grant them the new permissions listed above. A role with only `platform:security:update` still manages accounts that have no roles.

    The role names `__administrator`, `__manager` and `__customer` are reserved in any letter case. A custom role stored under one of these names stops granting the system role. Rename such roles before you upgrade.

## Granular catalog entity permissions

Catalog access can be configured separately for categories and products within a catalog. A role can be granted full write access to categories while limiting products to read-only, or vice versa. This replaces the umbrella `catalog:*` permissions that cover both entity types together.

Eight permissions are registered under the **Catalog** group in the role editor:

| Permission | Purpose |
| --- | --- |
| `catalog:categories:create` | Create categories |
| `catalog:categories:read` | View categories |
| `catalog:categories:update` | Edit categories |
| `catalog:categories:delete` | Delete categories |
| `catalog:products:create` | Create products |
| `catalog:products:read` | View products |
| `catalog:products:update` | Edit products |
| `catalog:products:delete` | Delete products |

All permissions are localized for the 13 Platform languages.

### Catalog scope

The new permissions support the existing **Selected catalog** scope. For example, a role can be granted `catalog:categories:update` only for Catalog A. Operations on entities outside the user's scoped catalogs return HTTP 403.

### Behavior in admin UI

The **Catalog** blade and detail blades respect entity-level permissions:

* The unified catalog list filters automatically to show only the entity types the user can read.
* Toolbar actions like **Add**, **Cut**, **Paste**, and **Delete** appear only for entity types the user has the corresponding permission for.
* **Save** and **Reset** on the category detail blade require `catalog:categories:update`. On the product detail blade, they require `catalog:products:update`.
* **Add variation** and **Delete variation** depend on `catalog:products:create` and `catalog:products:delete`.
* Read-only users still see **Copy ID** and **Copy SKU** actions.

### Backward compatibility

Existing roles that use the legacy `catalog:create`, `catalog:read`, `catalog:update`, and `catalog:delete` permissions continue to work unchanged. The Platform automatically maps each legacy permission to both entity-level equivalents:

| Legacy permission | Maps to |
| --- | --- |
| `catalog:create` | `catalog:categories:create` + `catalog:products:create` |
| `catalog:read` | `catalog:categories:read` + `catalog:products:read` |
| `catalog:update` | `catalog:categories:update` + `catalog:products:update` |
| `catalog:delete` | `catalog:categories:delete` + `catalog:products:delete` |

No migration is required for existing roles.

## Catalog linking permissions

Two permissions control whether a role can link entities into virtual, curated catalogs and categories. They extend the [granular catalog entity permissions](#granular-catalog-entity-permissions) above, splitting the linking action by entity type. A role can be allowed to link categories but not products, or the reverse.

| Permission | Purpose |
| --- | --- |
| `catalog:categories:link` | Link categories to other categories or catalogs. |
| `catalog:products:link` | Link products and variations to categories or catalogs. |

Linking happens in the virtual catalog mapping flow. Open a virtual catalog or category, use **Add > Link**, pick a physical catalog, then click **Map** to open the **Choose categories and items for mapping** picker.

### Configure linking permissions

To control linking for a role:

1. [Open or create a role](#create-new-role-and-assign-permissions).
1. Grant the permissions the role needs:

	* `catalog:products:link` lets the role link products and variations only.
	* `catalog:categories:link` lets the role link categories only.
	* Grant both for unrestricted linking, which matches the previous behavior.

1. Assign the role to the relevant users, for example a **Merchandising** role.

The role can now link only the entity types you granted.

### Mapping picker behavior

In the **Choose categories and items for mapping** picker, the role's linking permissions are enforced:

* Rows whose entity type the role cannot link are dimmed and non-selectable, with a warning banner that explains why.
* The backend enforces the same rule. Create-links and bulk-create-links requests return HTTP 403 for a disallowed entity type, so the restriction cannot be bypassed through the API.

A role that holds both linking permissions, like the administrator, sees no change. Both categories and products remain selectable.

!!! warning
    Linking previously required `catalog:categories:update` or `catalog:products:update`. It now requires the new `catalog:categories:link` and `catalog:products:link` permissions. Grant the matching link permission to any existing role that relied on the update permissions for linking, otherwise linking returns HTTP 403 for that role. Reaching the mapping picker through **Add --> Link** also requires a create permission (`catalog:create`, `catalog:categories:create`, or `catalog:products:create`).

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../sign-in-methods">← Managing sign-in methods</a>
    <a href="../administrator">Administrator →</a>
</div>