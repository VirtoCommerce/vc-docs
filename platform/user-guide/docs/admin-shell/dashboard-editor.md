# Customize Dashboard

The **Home** page of Admin Shell is a dashboard of widgets, for example **Total Sales**, **Recent orders**, or **Low stock**. The widgets come from the installed modules, and each user sees only the widgets their permissions allow. In the **Dashboard Editor**, an administrator decides which widgets each role sees, where the widgets are for everyone, and what users may change. No code is needed.

The Dashboard Editor is available with Admin Shell 3.1100.0 and higher and Platform 3.1101.0 and higher. It requires the **admin-shell:dashboard:manage** permission.

## Dashboard layers

The dashboard of a user is built in the following order:

1. The modules provide the widgets, with a default place and size.
1. The rules and the layout for everyone apply to all users.
1. The role rules hide widgets from the users of the selected roles.
1. The user's own layout sets the places and sizes the user chose.

A widget's permission always applies. No rule can show a widget to a user who does not have its permission. When a new module adds a widget, the widget appears at its default place, and your rules for the other widgets stay as they are.

## Open Dashboard Editor

To open the editor:

1. Click **Settings** in the main menu.
1. In the **Configuration** menu, select **Dashboard Editor** under **Back Office**.

The **Rules** tab lists every widget, the permission it needs, and who sees it:

![Dashboard Editor rules](media/dashboard-editor-rules.png){: style="display: block; margin: 0 auto;" }

## Choose who sees widget

To hide a widget or show it again:

1. On the **Rules** tab, click the pencil in the row of the widget.
1. Select one of the options:

    * **Everyone with the permission**: No rule. The widget's permission decides.
    * **Hidden from everyone**: No one sees the widget, administrators included.
    * **Hidden from selected roles**: Search for the roles and select them. A role without the widget's permission is grayed out, because its users do not see the widget anyway.

1. Click **Apply**.
1. Click **Save** in the toolbar.

The remaining widgets close up, so no gap is left on the dashboard.

!!! note
    * A widget is hidden by role only when every role of the user hides it. A user who has another role that does not hide the widget still sees it.
    * Role rules do not apply to administrators or to users without roles.
    * Hiding a widget is not access control. To protect the data, use permissions.

## Set layout for everyone

The layout for everyone is where each user starts. You set it on the **Home** page:

1. Open **Home** and click **Customize for everyone**. You can also click **Customize the layout on Home** on the **Personalization** tab of the editor.
1. Drag the widgets to their places and resize them.
1. Optionally, click **Widgets** to hide or show a widget for everyone. Click **Modules' layout** to return to the default places and sizes.

1. Optionally, select **Reset users' own layouts** to drop the places and sizes that users set for themselves.
1. Click **Save for everyone**.

Users who have not changed their dashboard see the new layout. Users who have changed it keep their own layout unless you reset it. A reset applies at the user's next visit.

## Choose what users may change

On the **Personalization** tab, select what users may do on their own **Home** page and click **Save**:

* **Move widgets**: When it is off, users see the places set for everyone.
* **Resize widgets**: When it is off, users see the sizes set for everyone.

![Personalization](media/dashboard-editor-personalization.png){: style="display: block; margin: 0 auto;" }

Turning an option off deletes nothing. The users' own layouts return when you turn it on again. To drop them, click **Reset users' layouts**.

Users cannot hide widgets themselves. Only the rules do.

## Transfer settings to another environment

The rules, the layout for everyone, and the personalization options can be edited and moved as one JSON document:

1. In the toolbar, click **Edit as JSON** and download the document.
1. On the other environment, open the **Dashboard Editor** and click **Edit as JSON**.
1. Upload or paste the document and click **Apply**. The editor shows the result.
1. Check the rules and click **Save**.

Roles are matched by name. A document that names a role missing from the environment is refused.

## Undo changes

The toolbar has two ways to go back:

* **Reset** drops the changes you have not saved yet.
* **Undo all changes** removes every rule and the layout for everyone, and lets users move and resize widgets again. Click **Save** to apply it.

If someone else changed the dashboard while you were editing, your changes are not saved. Click **Refresh** and make them again.

## Arrange your own dashboard

Every user can arrange their own **Home** page, as far as the personalization options allow:

* Drag a widget to move it, and resize it as needed. The layout is saved automatically.
* Click **Reset layout** to put every widget back to the layout set for everyone. The button appears after you have changed something.

The layout is stored on the server, so it is the same in every browser. In earlier versions, it was kept in the browser only. A layout from an earlier version is carried over at the first visit, unless an administrator has already set a layout for everyone.

On a phone, the widgets are stacked at full width.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../searching-and-filtering">← Searching and filtering lists</a>
    <a href="../background-jobs">Running background jobs →</a>
</div>
