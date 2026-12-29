# Connect the Platform to Virto OZ

Connect the Platform to your Virto OZ subscription once. After that, the Virto OZ chat opens from the main menu.

## Prerequisites

Before configuring the module, make sure you have:

* [The AI module and its requirements.](overview.md#requirements)
* A subscription key for your Virto OZ subscription. To get one, [contact our sales team](https://virtocommerce.com/contact-us). Treat the key as a password: the Platform stores it encrypted and never shows it again.
* The **Open AI menu** and **Register the platform with VirtoOZ** permissions.
* The back office opened over HTTPS, at the address your users use.

## Connect

The steps are the same in the classic back office and in [Admin Shell](../admin-shell/overview.md). Only the main menu item differs.

=== "Classic back office"

    To connect the Platform to Virto OZ:

    1. Click **Virto OZ - AI assistant** in the main menu. While the Platform is not connected, the **VirtoOZ registration** blade opens with the **Not connected** status.

        ![VirtoOZ registration blade, not connected](media/connecting-virto-oz-not-connected.png){: style="display: block; margin: 0 auto;" }

    1. Paste the subscription key into the **Subscription key** field.
    1. Click **Save subscription key**.

    The **VirtoOZ accepted the subscription key.** message appears and the status changes to **In sync**. The chat opens next to the blade.

    ![VirtoOZ registration blade, in sync](media/connecting-virto-oz-in-sync.png){: style="display: block; margin: 0 auto;" }

=== "Admin Shell"

    To connect the Platform to Virto OZ:

    1. Click **Home** in the main menu, then **Virto OZ**. While the Platform is not connected, the **VirtoOZ registration** blade opens with the **Not connected** status.

        ![VirtoOZ registration blade in Admin Shell, not connected](media/connecting-virto-oz-not-connected-admin-shell.png){: style="display: block; margin: 0 auto;" }

    1. Paste the subscription key into the **Subscription key** field.
    1. Click **Save subscription key**.

    The **VirtoOZ accepted the subscription key.** message appears and the status changes to **In sync**. The chat opens next to the blade.

    ![VirtoOZ registration blade in Admin Shell, in sync](media/connecting-virto-oz-in-sync-admin-shell.png){: style="display: block; margin: 0 auto;" }

From now on, the menu item opens the chat. To return to the registration blade, click **VirtoOZ registration** in the chat toolbar.

!!! warning
    Connecting creates an OAuth application named **VirtoOZ** in **Security → OAuth applications**. The Platform manages this application: do not edit or save it. On Platform versions lower than 3.1095.0, saving it changes the application's permissions and breaks the connection. If it was saved, click **Disconnect** in the **VirtoOZ registration** blade and connect again.

## Disconnect

To disconnect the Platform from Virto OZ:

1. Click **VirtoOZ registration** in the chat toolbar.
1. Click **Disconnect** in the toolbar.
1. Confirm in the dialog that opens.

    === "Classic back office"

        ![Disconnect confirmation dialog](media/connecting-virto-oz-disconnect.png){: style="display: block; margin: 0 auto;" }

    === "Admin Shell"

        ![Disconnect confirmation dialog in Admin Shell](media/connecting-virto-oz-disconnect-admin-shell.png){: style="display: block; margin: 0 auto;" }

The status changes to **Not connected**. The Platform removes the stored subscription key and the **VirtoOZ** OAuth application.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Overview</a>
    <a href="../using-virto-oz">Using Virto OZ →</a>
</div>
