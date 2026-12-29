# Manage Promotions

Managing promotions includes:

* [Creating new promotions.](#create-new-promotion)
* [Creating coupons and gift cards.](#create-coupons-and-gift-cards)
* [Editing promotions.](#edit-promotion)
* [Viewing promotion usage history.](#view-promotion-usage-history)
* [Deleting promotions.](#delete-promotion)

## Create new promotion

!!! Note
	To create a promotion, the user must have the [Manage promotions permission](../security/managing-users.md).

1. Click **Marketing** in the main menu.
1. In the next blade, click **Promotions**.
1. In the **Promotions** blade, click **Add** in the toolbar.
1. Fill in the following fields in the **New promotion** blade:

	![fields](media/create-promotion.png){: style="display: block; margin: 0 auto;" }

1. Optionally, set **Start date** and **Expiration date**. Without a start date, the promotion becomes active immediately. Without an expiration date, it is active until you deactivate it.
1. Click **Create** to save the changes. 

With Marketing module 3.1014.0 and higher, the expiration date cannot be earlier than the start date. The calendar does not let you select earlier days. If you type an earlier date, a message appears, and you cannot save the promotion until you correct it:

![Expiration date validation](media/promotion-dates-validation.png){: style="display: block; margin: 0 auto;" }

Your newly created promotion appears in the promotions list and on the Frontend:

![Coupons on the Frontend](media/coupon-frontend.png)

![Readmore](media/readmore.png){: width="25"} [Promotion rules](promotion-rules.md)

## Create coupons and gift cards

To create a coupon:

1. Click **Marketing** in the main menu.
1. In the next blade, click **Promotions**.
1. Click the required promotion in the **Promotions** blade.
1. In the new blade, click the **Coupons** widget. 
1. In the **Coupons** blade, click **Add** to add a coupon manually or **Import** to import a coupon via CSV.

	![path](media/add-coupon-path.png){: style="display: block; margin: 0 auto;" }
<br>
<br>
=== "Add coupon"

	1. Fill in the following fields:

		![fields](media/new-coupon-fields.png){: style="display: block; margin: 0 auto;" }

	1. Click **Save** in the toolbar to save the changes.

=== "Import coupon from CSV file"

	1. Fill in the following fields:

		![fields](media/import-coupons.png){: style="display: block; margin: 0 auto;" }

	1. Upload CSV file.
	1. Click **Start import**.

Your new coupon has been added to the promotion. The created coupons are stored in the **Coupons** widget.


## Edit promotion

To edit a promotion:

1. Click **Marketing** in the main menu.
1. In the next blade, click **Promotions**.
1. Click the required promotion in the **Promotions** blade.
1. In the next blade, edit the required fields. The expiration date cannot be earlier than the start date.
1. Click **Save** to save the changes.

The modifications have been saved.


## View promotion usage history

After you create a promotion, its usage history is stored in the corresponding widget:

1. Click **Marketing** in the main menu.
1. In the next blade, click **Promotions**.
1. Click the required promotion in the **Promotions** blade.
1. In the next blade, click the **Usage history** widget.
1. The next blade opens a list of orders where the promotion was applied. You can track how many times a coupon was used, identify which customers applied it, etc.

![Usage history](media/usage-history.png){: style="display: block; margin: 0 auto;" }

<br>
Applied coupons can also be viewed from **Orders** --> your order --> **Discounts** widget. 

## Delete promotion

To delete a promotion:

1. Follow steps 1-2 from the instruction above.
1. In the promotions list, check the promotion(s) you need to delete. 
1. Click **Delete** in the toolbar.
1. Confirm the deletion. 

The promotion has been removed from the promotions list.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../promotions-overview">← Promotions overview</a>
    <a href="../combining-active-promotions">Promotion combination policies →</a>
</div>