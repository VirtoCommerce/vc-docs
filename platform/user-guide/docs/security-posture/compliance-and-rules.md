# Compliance and Rules

The checks of the Security Posture module are linked to the requirements of security standards. The **Compliance** screen shows the result for each standard, and the **Rules** screen controls which checks run.

## Review compliance

To see the coverage of a standard:

1. In Admin Shell, open **Security** > **Compliance**.
1. In the filter, select a framework, for example **PCI DSS 4.0.1**.
1. Review the requirements. Each one is **Passing**, **Failing**, or **Risk accepted**, and lists the checks behind it.

    ![Compliance](media/compliance.png){: style="display: block; margin: 0 auto;" }

!!! warning
    The links between checks and requirements are proposals. Ask your assessor to verify them before you use the coverage as proof of compliance.

## Export evidence

To prepare evidence for an auditor, you need the **security-posture:evidence** permission:

1. Open **Security** > **Compliance** and select the framework.
1. Click **Export evidence (last 90 days)**.
1. Download the evidence pack as **JSON**, **OSCAL**, or **SARIF**.

The evidence pack contains the coverage, findings, and approvals for the period. It is sealed with a hash, so any later change to it is visible. Earlier packs are listed under **Evidence packs**.

## Activate rule update

Rules come in packs. A new version of a pack does not run until a person with the **security-posture:manage** permission activates it. There are two exceptions: the built-in rules are updated together with the module, and you can set a Virto Commerce feed to activate new versions automatically.

To review an update:

1. Open **Security** > **Rules**.
1. Under **Updates waiting for review**, check how the update changes the score and the findings.
1. Click **Activate** to use the new version or **Dismiss** to skip it.

    ![Rule updates](media/rule-updates.png){: style="display: block; margin: 0 auto;" }

After the activation, the installation is scanned again. The person who set up a source cannot activate the updates from it.

## Rule sources

Rule packs and vulnerability data come from sources. The module checks them every hour. The following kinds are available:

| Source | What it provides |
| --- | --- |
| Built in | The rules supplied with the module. |
| Signed feed | Rule packs or advisories from a URL or a folder, protected with a signature. |
| GitHub repository | Rule packs and advisories of your company. |
| Folder on the server | Rule packs and advisories for installations without internet access. |
| OSV vulnerabilities | Known vulnerabilities of the installed NuGet packages. |
| GitHub Advisory Database | A second database of package vulnerabilities. |
| CISA Known Exploited Vulnerabilities | Marks the vulnerabilities that are used in real attacks. |

To add a source:

1. Open **Security** > **Rules** > **Sources**.
1. Click **Add source** and select the kind.
1. Enter the name and, depending on the kind, the location and the token.
1. Click **Save and check**.

Virto Commerce also provides a feed of security advisories for customers. It needs a SAS token from Virto Commerce. To turn the feed on, find **Virto Commerce security advisories (customers)** in the list of sources, click **Enter token**, paste the token or the whole URL you received, and click **Save and check**. The token is stored encrypted and is not shown again.

## Write custom rule

To check a requirement of your own:

1. Open **Security** > **Rules** > **Custom rule**.
1. Enter the ID, the title, the severity, what the rule checks, and how to fix the problem.
1. Enter the condition as a CEL expression that is true when the installation is fine.
1. Click **Test on this installation** to see the result.
1. Click **Send for activation**. Another person activates the rule under **Updates**.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../security-guard">← Security Guard</a>
    <a href="../settings">Settings →</a>
</div>
