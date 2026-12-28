# Overview

The **Contacts (or Customer)** module allows you to manage various profiles within Virto Commerce, which includes companies, vendors, and individual customers.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-customer)

[![Download](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-customer/releases)

[![video tutorial](media/video-tutorial-button.png)](https://youtu.be/pGv8uF0iiyc?si=dyhOu5MuUfKVqfB0)

## Key features

The diagram below illustrates the interconnections among various key entities within the Contacts module:

![Contacts module entity chart](media/entity-chart.png){: style="display: block; margin: 0 auto;" }

The Contacts module features are:

* **Many-to-many company entity hierarchy:** Each company entity can contain multiple companies, along with individual users. This is Virto Commerce's parent/child organization structure, often called account hierarchy elsewhere. See [Company hierarchies](company-hierarchies.md).
* **Link to user accounts:** You can link your contact profiles to the account credentials (e.g. email or username) they use to shop in your store.
* **Easy contact management:** You can create, link, edit, or remove your contacts with just a few clicks.
* [User groups](../catalog-personalization/user-groups.md): You can create groups that include specific users. This can be useful for targeting promotions, offering special prices to specific customers, etc. 
* **Connection to Frontend:** You can link all your contacts and their hierarchy to the Frontend Application.
* [Organization-scoped roles](managing-organization-roles.md): You can grant a role to a whole organization so every employee inherits it, or to a single membership.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../order-management/overview">← Order module overview</a>
    <a href="../managing-contacts">Managing companies and contacts →</a>
</div>