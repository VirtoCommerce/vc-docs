# Manage Connected Agents

In Admin Shell, you can see which agents are connected, disconnect them, check what they did, and switch their tools off. The screens are in **Settings**, in the **AI agents (MCP)** group.

## View connected agents

To view the agents:

1. Click **Settings** in the main menu.
1. In the **AI agents (MCP)** group, select **Connected agents**.

    ![Connected agents](media/connected-agents.png){: style="display: block; margin: 0 auto;" }

Every user sees their own agents. With the `mcp:manage` permission, you see the agents of all users.

For each agent, the list shows the user, the last use, the date of connection, the number of active sign-ins, and the MCP endpoint. An agent that connected without an administrator is marked **Self-registered**. Use the search box to find an agent by its name, client ID, or user. Use the filter to show only self-registered agents or only those registered by an administrator.

## Disconnect agent

To disconnect an agent:

1. In **Connected agents**, click **Disconnect** in the row of the agent.
1. Click **Confirm**.

    ![Disconnect agent](media/disconnect-agent.png){: style="display: block; margin: 0 auto;" }

The next request of the agent is refused. To use it again, the user signs in and allows access once more.

Disconnecting does not cancel the work the agent already handed over:

* Changes submitted for approval stay in **Agent approvals** and can still be approved. Reject them there if needed.
* Background jobs the agent started keep running.

The OAuth application of the agent stays in [OAuth applications](../security/oauth-applications.md). Delete it there to disconnect the agent for all users.

## Check agent activity

**Agent audit log** lists every tool call with the user, the agent, the outcome, and the duration. You need the `mcp:audit:read` permission.

To find a call:

1. In the **AI agents (MCP)** group, select **Agent audit log**.
1. Search by the tool name or by the trace ID the agent shows with an error. You can also filter by outcome and scope.
1. Select a call to view its details. If the call submitted or applied a change, the page links to that change.

By default, the log keeps entries for 90 days. Change this period in the **Audit retention (days)** setting. If tool arguments may contain personal data, switch off **Record tool call arguments**.

## Switch tools off

**Agent tools** lists every tool with its kind: **Read**, **Write**, or **Approval**. A tool that changes data after an approval can show both **Write** and **Approval**. You need the `mcp:manage` permission.

To switch a tool off:

1. In the **AI agents (MCP)** group, select **Agent tools**.
1. Turn the switch of the tool off.

Agents no longer see the tool, and its waiting changes cannot be approved until you switch it on again. No restart is needed. To stop all back-office agents at once, switch off the scope with the **/admin/mcp** address on the same page. Other scopes have their own switches.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../agent-approvals">← Agent approvals</a>
    <a href="../store-admin-toolset">Store admin toolset →</a>
</div>
