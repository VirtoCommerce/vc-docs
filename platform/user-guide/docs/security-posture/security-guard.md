# Security Guard

**Security Guard** checks risky administrative changes at the moment someone makes them. Depending on the mode, it records them or allows them for operators only. To open it, select **Guard** in the **Security** menu of Admin Shell.

## Modes

Security Guard has three modes:

| Mode | Behavior | Use it for |
| --- | --- | --- |
| Off | Nothing is checked or recorded. | Local development and troubleshooting. |
| Observe | Every risky change is recorded. Nothing is stopped. This is the default mode. | Development and the first week on a live store. |
| Protect | Only operators and trusted clients can make risky changes. Repeated sign-in attempts are limited. | Production. |

![Security Guard modes](media/security-guard-modes.png){: style="display: block; margin: 0 auto;" }

In **Protect**, the following changes need an operator:

* Turning a customer account into a back office account.
* Making a user an administrator or assigning a role with security permissions.
* Adding a security permission to a role.
* Turning off two-factor authentication or lockout for a user.
* Saving an API key for a user with security permissions.
* Allowing an OAuth application to sign in with client credentials.
* Installing, updating, or removing a module.
* Changing the settings of Security Guard or the security emails.

Security permissions are the permissions to manage users, roles, modules, and platform settings, and the **security-posture:manage** and **security-posture:approve** permissions.

Other sensitive changes, for example setting another user's password, changing a security setting, or [logging in on behalf of a user](../security/login-on-behalf.md), are recorded and not stopped.

## Change mode

You need the **security-posture:manage** permission.

To change the mode:

1. Open **Security** > **Guard**.
1. Under **Mode**, select the mode. A confirmation dialog opens.
1. For **Protect**, check the people who would be blocked, based on their changes of the last 7 days. Click **Make them temporary operators** if they need to continue their work.
1. Confirm the change.

**Protect** starts at once for everyone. It can be turned on only when another person is able to approve requests. To leave **Protect**, you send a request, and the mode stays on until another person approves it.

!!! note
    Before you turn on **Protect**, complete the [preparation steps](set-up-security-posture.md#prepare-security-guard). Module updates from the back office also need an operator in this mode, so plan them with a permanent or temporary operator.

## Operators

An operator is a person who can make risky changes in **Protect**:

* **Permanent operators** are listed in the server configuration under `SecurityPosture:Guard:Operators`. The Security Guard screen shows them as read-only. A change to the list needs a restart.
* **Temporary operators** are back office users who receive the rights for 1 hour, 4 hours, or 1 day.

A person who is not an operator sees a message that the change was stopped by Security Guard. API requests receive the 403 status.

### Add temporary operator

To let other people make risky changes for a limited time:

1. Open **Security** > **Guard**.
1. Under **Operators**, click **Add a temporary operator**.
1. Select the users and the period, and enter the reason.
1. Click **Make temporary operators**.

The rights start at once and end on their own. You need the **security-posture:manage** or **security-posture:approve** permission to add other people. To end the rights earlier, click **Revoke**. This needs the **security-posture:manage** permission.

If you add yourself, the request waits in **Approvals** until another person approves it.

### Open emergency access

If a change cannot wait and nobody can approve it, a security officer or an approver can open operator rights for themselves for 1 hour. Select **Emergency: only me, 1 hour, without a second person** in the form and click **Open emergency access**. The access is recorded, shown to everyone on the Security Guard screen, and reported by email.

## Trusted clients

A trusted client is an integration that is allowed to make risky changes in **Protect**, for example an ERP synchronization. Add its OAuth client ID to the **Trusted integrations** setting in **Settings** > **Security Posture** > **Guard**. The changes of trusted clients are recorded.

## Review events

**Last 7 days** shows how many changes were blocked and recorded. Click **All events** to open the log. Use the views **All**, **Blocked**, **Allowed by exception**, and **Recorded**. Each event shows the result, the change, the person, and the reason it was allowed or stopped.

## Emergency stop

If you suspect that a password or a session was stolen, click **Emergency stop** and confirm. You need the **security-posture:manage** permission. Emergency stop:

* Ends the rights of all temporary operators.
* Rejects the waiting access requests.
* Signs out all back office users except you.

Customers on the Frontend are not affected.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../findings-and-approvals">← Managing findings and approvals</a>
    <a href="../compliance-and-rules">Compliance and rules →</a>
</div>
