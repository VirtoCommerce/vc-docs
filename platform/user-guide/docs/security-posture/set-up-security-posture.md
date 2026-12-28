# Set Up Security Posture

This page explains how to install the module, assign the security roles, and prepare the installation for the **Protect** mode of Security Guard. You need at least two people: one requests changes, and the other approves them.

## Install module

To install the module:

1. [Install](../modules-installation.md) the **Security Posture** module and restart the Platform.
1. In Admin Shell, open **Security** > **Security posture**. The first scan starts in the background, and the score appears shortly after the start.

After installation, the built-in rules are active and Security Guard is in the **Observe** mode: it records risky changes and stops nothing. The module does not change your settings until a person approves a fix.

## Assign roles

[Create the roles](../security/roles-and-permissions.md) and assign the first two to different people:

| Role | Permissions | Responsibility |
| --- | --- | --- |
| Security officer | security-posture:access<br>security-posture:read<br>security-posture:assess<br>security-posture:remediate<br>security-posture:accept-risk<br>security-posture:evidence<br>security-posture:manage | Reviews findings, requests fixes, manages rules and Security Guard, and exports evidence. |
| Security approver | security-posture:access<br>security-posture:read<br>security-posture:approve | Approves or rejects fixes, risk acceptances, and Security Guard requests. |
| Auditor (optional) | security-posture:access<br>security-posture:read<br>security-posture:evidence | Reads the coverage and downloads evidence. |

A person can never approve their own request, even if they have all the permissions.

## Prepare Security Guard

Complete these steps before you turn on **Protect**:

1. Name the permanent operators, the one or two administrators who regularly make security changes. Add their user names to the configuration and restart the Platform:

    ```json title="appsettings.json"
    "SecurityPosture": {
      "Guard": {
        "Operators": [ "admin" ]
      }
    }
    ```

1. Make sure that the security officer and the security approver roles belong to two different people.
1. If an integration changes users, roles, or settings through the API, add its OAuth client ID to the **Trusted integrations** setting in **Settings** > **Security Posture** > **Guard**.
1. Leave Security Guard in **Observe** for about a week and review the recorded changes.
1. [Turn on **Protect**](security-guard.md#change-mode).

## Check sources

The module compares the installed NuGet packages with two public databases and gets rule updates and the list of Stable releases from Virto Commerce. Your server must be able to reach the following hosts:

| Source | Host | Data sent |
| --- | --- | --- |
| OSV.dev | api.osv.dev | Names and versions of the installed packages. |
| CISA Known Exploited Vulnerabilities | www.cisa.gov | None. |
| Virto Commerce rules (public) | vcsecurityfeeds.z13.web.core.windows.net | None. |
| List of Stable releases | raw.githubusercontent.com | None. |

If your policy does not allow these requests, open **Security** > **Rules** > **Sources** and disable the first three sources. For the list of Stable releases, set `SecurityPosture:StableReleasesUrl` to your own copy. Without the list, the module does not check whether the Platform release is up to date. For an installation without internet access, use a folder on the server or a signed feed [as a source](compliance-and-rules.md#rule-sources).

## Hosting notes

The following settings depend on how the Platform is hosted:

* If the Platform runs behind a proxy or listens on several addresses, set `SecurityPosture:SelfUrl` to the address the module can use to reach its own Platform.
* If you run several Platform instances, share the Data Protection keys between them, for example in Redis. Otherwise, one instance cannot read a source token saved on another.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Security Posture module overview</a>
    <a href="../findings-and-approvals">Managing findings and approvals →</a>
</div>
