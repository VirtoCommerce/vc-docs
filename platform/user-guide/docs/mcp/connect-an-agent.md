# Connect AI Agent

To connect an agent, add the MCP address of your back office to it, sign in, and allow access. Agents that identify themselves to the Platform, such as Claude Code, Claude Desktop, and claude.ai, need nothing but the address. An administrator does not have to register them first.

## Prerequisites

Before connecting the agent, make sure you have:

* Platform 3.1100.0 and higher and MCP module 3.1002.0 and higher.
* The MCP address from your administrator. It is the public HTTPS address of the Platform followed by **/admin/mcp**, for example, **https://admin.example.com/admin/mcp**.
* A back-office account with the permissions for the work you want the agent to do.
* A client ID, if your agent does not register itself. An administrator creates it in [OAuth applications](../security/oauth-applications.md).

## Add address to agent

The menu names of the agents change from release to release. If a step does not match, check the documentation of the agent.

### Claude Code

1. Run the following command in a terminal. Replace the address with yours:

    ```bash
    claude mcp add --transport http virto https://admin.example.com/admin/mcp
    ```

1. In Claude Code, run `/mcp`, select **virto**, and choose **Authenticate**. The sign-in page of the Platform opens in your browser.
1. [Sign in and allow access](#sign-in-and-allow-access).

### Claude Desktop and claude.ai

1. Open **Settings** --> **Connectors** and select **Add custom connector**.
1. Enter a name and the MCP address. Leave **Advanced settings** empty.
1. Click **Connect**, then [sign in and allow access](#sign-in-and-allow-access).

!!! note
    claude.ai, Claude Desktop, and ChatGPT connect from their own cloud, so the address must be reachable from the internet over HTTPS.

### VS Code

1. Add the server to the **.vscode/mcp.json** file of your project:

    ```json title=".vscode/mcp.json"
    {
      "servers": {
        "virto": { "type": "http", "url": "https://admin.example.com/admin/mcp" }
      }
    }
    ```

1. Click **Start** above the server, then [sign in and allow access](#sign-in-and-allow-access). If VS Code asks for a client ID, enter the one from your administrator.

### Agents that need client ID

ChatGPT does not register itself. The same applies to any agent that does not support client ID metadata documents.

1. Ask your administrator for a client ID.
1. Add the MCP address to the agent, choose OAuth authentication, and enter the client ID.
1. [Sign in and allow access](#sign-in-and-allow-access).

For Claude Code with a client ID, add two parameters to the command: `--client-id <client id> --callback-port 65111`. The port must match the redirect URI of the OAuth application.

## Sign in and allow access

1. Sign in with your own back-office account.
1. The consent page opens. Check who asks for access, for which account, and what the agent will be able to do:

    ![Consent page](media/consent-page.png){: style="display: block; margin: 0 auto;" }

1. Click **Allow**. The agent gets access to the MCP address shown on the page and can use everything your account is allowed to use there. To share nothing with the agent, click **Cancel**.

The page marks an agent that registered itself and names the site it comes from, such as **claude.ai**. An agent that returns to an app on your computer, such as Claude Code, asks for consent at every sign-in.

!!! warning
    Allow access only if you started this sign-in yourself, just now. Any app on your computer can use the name of a known agent.

## Check connection

Ask the agent "What can you do in Virto Commerce?". The agent lists the tools available to you.

The agent also appears in **Connected agents**, where you can [disconnect it](connected-agents.md#disconnect-agent) at any time.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| The sign-in ends with an error page. | The redirect URI or the callback port does not match the OAuth application. Ask your administrator to check it. |
| **The specified 'client_id' is invalid**. | The agent does not register itself, or the Platform cannot use its document. Ask for a client ID. |
| **This client application is not allowed to use the specified resource(s)**. | The address is not opened for agents, or it accepts only registered agents. Ask your administrator to check the configuration. |
| The agent sees fewer tools than you expect. | Your role lacks the permissions of these tools, or an administrator switched them off. |
| claude.ai or ChatGPT cannot reach the address. | The address is not available from the internet. |


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← MCP module overview</a>
    <a href="../agent-approvals">Agent approvals →</a>
</div>
