# Manage Findings and Approvals

A finding is a problem that a scan found, for example an outdated package or a store without a second sign-in factor. You can fix it, ask for an automatic fix, or accept the risk for a limited time. Fixes made by the module and risk acceptances need the approval of another person.

## Review findings

To review a finding:

1. In Admin Shell, open **Security** > **Findings**.
1. Use the search and the filters, for example by state or severity, to narrow the list.
1. Click a finding to open its details:

    ![Finding details](media/finding.png){: style="display: block; margin: 0 auto;" }

The details show:

* **How to fix**: The steps, the due date, and whether the module can apply the fix itself (**Automatic fix**).
* **Why it matters**: The reason for the check and the related requirements of security standards.
* **What the check saw**: The current and the expected values.
* **History**, in the toolbar: Scans, requests, and decisions for this finding.

By default, a critical finding is due in 7 days, a high one in 30 days, a medium one in 90 days, and a low one in 180 days.

After you fix a problem yourself, click **Scan now**. If the problem is gone, the finding is closed. If a closed problem appears again, the finding is marked **Came back**.

## Request automatic fix

To ask for a fix that the module applies itself:

1. Open the finding and click **Request fix**.
1. Check the current and the new values and what the change affects.
1. Optionally, enter a note for the approver.
1. Click **Submit request**.

    ![Request fix](media/request-fix.png){: style="display: block; margin: 0 auto;" }

Nothing changes until another person approves the request. A pending request expires after 7 days.

## Accept risk

If you cannot fix a problem now, accept the risk for up to 90 days:

1. Open the finding and click **Accept the risk**.
1. Enter why the risk is acceptable for now and, optionally, what reduces the risk meanwhile.
1. Select the end date.
1. Click **Submit**. If other open findings have the same problem, click **Send for all** to send one request for all of them.

    ![Accept risk](media/accept-risk.png){: style="display: block; margin: 0 auto;" }

After the approval, the finding is marked **Risk accepted**. The accepted risk still lowers the score. On the end date, the finding opens again.

## Approve or reject request

You need the **security-posture:approve** permission. You cannot decide on your own request.

To decide on a request:

1. Open **Security** > **Approvals**. The page lists the requests for fixes, risk acceptances, temporary operator access, and leaving **Protect**.
1. Check what changes, what it affects, and the note of the requester.
1. Click **Approve and apply** for a fix, **Accept the risk** for a risk acceptance, or **Approve** for a Security Guard request. To decline a request, click **Reject**.

    ![Approve request](media/approve-request.png){: style="display: block; margin: 0 auto;" }

An approved fix is applied at once, and the module checks the finding again. If the fix causes a problem, a user with the **security-posture:approve** permission can open the finding and click **Undo the fix**.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../set-up-security-posture">← Setting up Security Posture</a>
    <a href="../security-guard">Security Guard →</a>
</div>
