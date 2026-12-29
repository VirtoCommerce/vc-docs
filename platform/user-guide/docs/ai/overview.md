# Overview

The **AI** module brings the [Virto OZ](../glossary.md#virto-oz) AI assistant into the back office. Virto OZ answers questions and carries out actions with the Platform data. It works on behalf of the signed-in user and with that user's permissions.

What Virto OZ can do depends on the installed modules. Modules can offer Virto OZ their own AI tools and agents, and the AI module passes them on to Virto OZ.

Virto OZ is available in:

* The classic back office.
* [Admin Shell.](../admin-shell/overview.md)
* [The marketplace operator portal.](/marketplace/user-guide/latest/Operator-portal/virto-oz)

To start using Virto OZ, [contact our sales team](https://virtocommerce.com/contact-us) for a subscription key.

## Key features

* **One-step connection**: Connect the Platform with a single subscription key. The Platform registers itself with Virto OZ.
* **User permissions**: Virto OZ acts with the permissions of the signed-in user, who allows that access once.
* **Automatic retries**: When Virto OZ is busy or unreachable, the Platform sends the request again on its own.
* **Both back offices**: The classic back office and Admin Shell show the same chat and registration blades.

## Requirements

* [Virto Commerce Platform, version 3.1076.22 or higher.](https://github.com/VirtoCommerce/vc-platform/releases/tag/3.1076.22)
* [Background Jobs module, version 3.1052.0 or higher.](https://github.com/VirtoCommerce/vc-module-background-jobs/releases/tag/3.1052.0)
* AI module, version 3.1002.0 or higher.
* Optional: [Admin Angular JS module, version 3.1098.0 or higher.](https://github.com/VirtoCommerce/vc-module-admin-angular-js/releases/tag/3.1098.0) It provides the classic back office starting with Platform 3.1092.0. Earlier Platform versions include the classic back office.
* Optional: [Admin Shell module, version 3.1104.0 or higher.](https://github.com/VirtoCommerce/vc-module-admin-shell/releases/tag/3.1104.0) It is needed to use Virto OZ in Admin Shell.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../contentful/overview">← Contentful module overview</a>
    <a href="../connecting-virto-oz">Connecting to Virto OZ →</a>
</div>
