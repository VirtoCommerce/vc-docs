# Manage User Accounts

Managing user accounts includes:

* [Creating new users.](managing-users.md#create-new-users-and-assign-roles-to-them)
* [Editing user accounts.](managing-users.md#edit-user-account)
* [Assigning roles to the users.](managing-users.md#assign-roles-to-users)
* [Choosing how users sign in.](sign-in-methods.md)

## Create new users and assign roles to them

After installing Virto Commerce Platform, a single user with administrator rights will be automatically created. Following this, you will need to create additional users and assign roles to them based on your company's requirements. Administrators can manage all users and roles. Other users need the [user management permissions](roles-and-permissions.md#user-management-permissions), which can be limited to specific roles and account types.

To create new users and assign roles to them:

1. Click **Security** in the main menu.
1. In the next blade, click **Users** to open the **Users** blade.
1. Click **Add** in the toolbar.

	![Path](media/add-user-path.png){: style="display: block; margin: 0 auto;" }

1. Fill in the fields. Each user must have at least one role assigned. Starting with Platform 3.1123.0, setting a password for a new user requires the `platform:security:update:credentials` permission. Without a password, an employee signs in with [another method](sign-in-methods.md).

	![New user](media/new-account-screen.png){: style="display: block; margin: 0 auto;" width="700"}

1. Click **Create** to save the changes.

Your new user has been added to the list in the **Users** blade.

## Edit user account

To edit a user:

1. Follow steps 1-2 from the instruction above.
1. In the **Users** blade, select the required user and edit the following fields in the next blade. 

	![Managing user details](media/managing-user-details.png){: style="display: block; margin: 0 auto;" }

1. Confirm changes.

The modifications have been saved.

!!! note
    Starting with Platform 3.1123.0, changing the user name or email of another user requires the `platform:security:update:credentials` permission. To give a user a new password, use the [Sign-in methods](sign-in-methods.md#give-user-new-password) widget.

!!! note
    When [MFA](../mfa/overview.md) requires a code at sign-in, the code is sent to the user's email, confirmed or not, and entering it confirms the email. A user [with lockout disabled](../mfa/enabling-mfa.md#users-with-lockout-disabled) cannot complete such a sign-in.

![Readmore](media/readmore.png){: width="25"} [Login on behalf](login-on-behalf.md)

![Readmore](media/readmore.png){: width="25"} [API keys](api-key.md)

![Readmore](media/readmore.png){: width="25"} [Sign-in methods and passwords](sign-in-methods.md)

![Readmore](media/readmore.png){: width="25"} [Requiring MFA for a user](../mfa/enabling-mfa.md#assign-mfa-mode-to-users-in-admin-managed-and-customer-choice-stores)

## Assign roles to users

To assign roles to users:

1. Follow steps 1-2 from the instruction above.
1. In the **Users** blade, select the required user.
1. In the **User information** blade, click the **Roles** widget.
1. In the **Manage roles** blade, click **Assign** in the toolbar.
1. In the **Assign roles** blade, check the roles to be assigned to the user.
1. Click **OK** to save the changes.

![path](media/assigning-roles-path.png){: style="display: block; margin: 0 auto;" }

The role has been assigned to the user.

### Only assignable roles are shown

Starting with Platform 3.1111.0 (Stable 16: 3.1076.27), the **Assign roles** blade and the new user wizard list only the roles you are allowed to assign to this user. The list depends on the scopes of your `platform:security:update:role` permission and on the user's account type. **Remove** is unavailable for roles you are not allowed to remove. Administrators see every role.

For example, a support user limited to **Order Desk** and **Catalog Viewer** for Customer accounts sees only these two roles:

![Only assignable roles in the Assign roles blade](media/assignable-roles-classic.png){: style="display: block; margin: 0 auto;" }

[Admin Shell](../admin-shell/overview.md) shows the same list in the **Roles** field of the user:

![Only assignable roles in the Roles field](media/assignable-roles-admin-shell.png){: style="display: block; margin: 0 auto;" }

The **Account type** field is read-only without the `platform:security:update:accounttype` permission, and the administrator switch is read-only without `platform:security:update:administrator`. In Admin AngularJS 3.1104.0 and higher and Admin Shell 3.1106.0 and higher, the switch is always visible, so you can see whether the account is an administrator, and a hint explains why you cannot change it:

![Read-only administrator switch in Admin Shell](media/administrator-switch-read-only.png){: style="display: block; margin: 0 auto;" }

If you open an account you are not allowed to manage, a banner explains why and the fields are read-only.

![Readmore](media/readmore.png){: width="25"} [User management permissions](roles-and-permissions.md#user-management-permissions)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Security module overview</a>
    <a href="../sign-in-methods">Managing sign-in methods →</a>
</div>