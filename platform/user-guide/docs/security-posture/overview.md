# Security Posture

The **Security Posture** module checks how securely your Virto Commerce installation is configured, shows what to fix first, and controls risky administrative changes. It scans the Platform settings, users and roles, API keys, OAuth applications, installed modules, and stores, and turns every problem into a finding with instructions for fixing it.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-security-posture)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-security-posture/releases)

## Key features

With the Security Posture module, you can:

* Get a security score from 0 to 100 and follow how it changes.
* Work through [findings](findings-and-approvals.md) with a severity, a due date, and a described fix.
* Request automatic fixes and accept risks for a limited time. Another person approves each request.
* Record or stop risky changes, such as making a user an administrator, with [Security Guard](security-guard.md).
* See the coverage of standards such as PCI DSS 4.0.1 and OWASP ASVS 5.0, and [export evidence](compliance-and-rules.md) for an auditor.
* Check installed packages against public vulnerability databases.
* Receive [security emails](settings.md#security-emails) about new findings, stopped changes, and requests.
* Let AI agents read the posture and prepare requests through the MCP module.

## Prerequisites

Before using the module, make sure you have:

* Security Posture module 3.1100.0 or higher.
* Platform 3.1113.0 or higher.
* SQL Server, MySQL, or PostgreSQL as the Platform database.

The following modules are optional:

| Module | Version | What it adds |
| --- | --- | --- |
| Admin Shell | 3.1103.0 or higher | The **Security** screens described in this guide. Without Admin Shell, the module works through the REST API and MCP only. |
| Notifications | 3.1018.0 or higher | Security emails. |
| Store | 3.1015.0 or higher | Checks of store settings. |
| MCP | 3.1004.0 or higher | Tools and prompts for AI agents. |

## Security posture screen

To open it, select **Security posture** in the **Security** menu of Admin Shell. The screen has the following parts:

* **Set up Security Posture**: The [setup](set-up-security-posture.md) in three stages, shown at the top until it is done.
* **What needs you**: Requests that wait for you, problems that came back, overdue findings, rule updates, and Security Guard alerts.
* **Security score**: The score, the target, the change during the last week, and the open findings by category.
* **Start here**: The fixes that add the most points.

![Security score](media/security-score.png){: style="display: block; margin: 0 auto;" }

The toolbar has three buttons:

* **Scan now** starts a scan.
* **Scan history** lists earlier scans.
* **Download PDF** prints the open findings for your team.

## When scans run

The module scans the installation:

* After the Platform starts, once a day for each version of the module.
* Every day at 03:00 UTC. You can change the [schedule](settings.md#general-settings).
* After a platform setting or the security data of a user changes. Other changes, for example in roles, API keys, or modules, are checked every 10 minutes.
* After a rule update is activated.
* When a user clicks **Scan now** or an agent requests a scan.

!!! note
    Set `ASPNETCORE_ENVIRONMENT` correctly on every environment. Most hardening checks apply to **Production** only.

## AI agents

When the MCP module is installed, an agent connected to `/admin/mcp` can summarize the posture, list and explain findings, run a scan, request a fix or a risk acceptance, and export evidence. The agent works with the permissions of the signed-in user. It cannot approve or reject requests, and it cannot change Security Guard.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../security/settings">← Security module settings</a>
    <a href="../set-up-security-posture">Setting up Security Posture →</a>
</div>
