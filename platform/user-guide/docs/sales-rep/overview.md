# Overview

The **Sales Rep** module turns selected users into sales representatives who serve a defined set of customer organizations. It provides a back-office application for administrators to create, assign, and manage reps.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-sales-rep)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-sales-rep/releases)

## Key features

With the Sales Rep module, you can:

* **Manage sales representatives**: Create, edit, block, unblock, and delete reps.
* **Assign customers to a rep**: Give a rep the customer organizations they serve through a per-organization role. A global role marks a user as a rep without tying them to any specific customer.
* **Assign a rep role**: Choose the **Sales Representative** role, or the **Advanced Sales Representative** role, which also grants the rep access to the document library on the Frontend.
* **Upload sales materials**: Add documents to a document library that Advanced Sales Representatives can browse, open, and download on the Frontend.
* **Manage the rep's login account**: Set the store, password, and lockout.
* **Reuse existing data**: Model a rep from a contact, a login account, and a role, with no new data structures.
* **Show reps to buyers**: Let buyers see the sales reps supporting their organization.
* **Show customers to reps**: Let reps see the customers they serve, each with the rep's latest order for that customer.
* **Show a customer card**: Display the organization, primary contact, and account type.
* **List and filter orders**: Show the orders a rep created for their customers.
* **Contact customers**: Let reps send a push notification or an email to the members of one or several customer organizations. Sending to several customers at once requires version 3.1028.0 or higher.
* **Call a customer**: Let reps call a customer from the customer list or profile. Requires version 3.1024.0 or higher.
* **Show sales statistics**: Compare the sales, orders, and average order value of a rep's customers with last year. The **Reporting** page requires version 3.1026.0 or higher, and the statistics on the customer profile require 3.1029.0 or higher.
* **Toggle the Frontend UI**: Enable or disable the Frontend Sales Rep UI per store.

![Readmore](media/readmore.png){: width="25"} [Using the Sales Rep Hub on the Frontend](/storefront/user-guide/latest/account/sales-rep-hub)

The diagram below illustrates the dependencies of the Sales Rep module:

![Key entities](media/key-entities.png){: style="display: block; margin: 0 auto;" }

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../return/overview">← Return module overview</a>
    <a href="../enabling-sales-rep">Enabling Sales Reps app→</a>
</div>