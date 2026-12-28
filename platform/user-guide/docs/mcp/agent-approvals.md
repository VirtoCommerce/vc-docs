# Review Agent Changes

Some tools change data that customers see or that is hard to restore. When an agent calls such a tool, nothing changes at first. The agent submits the change with a preview and gives the user the ID of the change. The change waits in **Agent approvals** until an approver decides.

To review changes, you need the `mcp:approve` permission. You also need the permissions of the tool itself, because an approved change runs under your account.

## Approve or reject change

To review a change:

1. In Admin Shell, click **Settings** in the main menu.
1. In the **AI agents (MCP)** group, select **Agent approvals**. The menu shows how many changes wait for you.
1. Select a change.
1. In **What will change**, compare the current and the new values. Read the warnings under **Check before approving**.
1. In **Request**, check who asked for the change and when it expires.
1. Optionally, enter a **Comment** for the requester and the audit log.
1. Click **Approve** or **Reject** in the toolbar and confirm.

**Approve** runs the tool right away. The status changes to **Applied** or **Failed**, and the page shows what changed. A rejected change never runs.

## Rules

Keep in mind that:

* Users cannot approve their own changes unless the **Allow self-approval** setting is on.
* A change that nobody reviews expires after 72 hours. The **Pending change lifetime (hours)** setting changes this period.
* At approval, the Platform checks again that the requester may still make the change. If not, the approval is refused, and you can reject the change.
* The preview shows the data as they were when the change was submitted, but the change is applied to the current data. For example, a payment method added to a store in the meantime can be removed by a change that holds the complete list of methods.
* A change runs only once, even if two people approve it at the same time.

!!! note
    Approve soon. If the store, product, or other object was changed after the request, reject the change and ask the requester to submit it again.

An approver can also review changes from their own agent. The change is applied only after the approver confirms it in the chat. With an agent that cannot ask for confirmation, use **Agent approvals**.

## Settings

To change the approval rules, open **Settings** and find the following settings:

| Setting | Default | Description |
| --- | --- | --- |
| **Allow self-approval** | Off | Lets users approve the changes they requested. |
| **Pending change lifetime (hours)** | 72 | The time after which a change can no longer be approved. |
| **Pending change retention (days)** | 90 | The time after which applied, failed, rejected, and expired changes are deleted. |


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../connect-an-agent">← Connecting AI agent</a>
    <a href="../connected-agents">Managing connected agents →</a>
</div>
