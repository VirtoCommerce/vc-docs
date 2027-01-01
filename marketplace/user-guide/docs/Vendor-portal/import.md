# Import: Upload your catalog from a CSV file

In the Virto Commerce vendor portal, sellers upload their whole catalog, products and offers, from a CSV file; an Excel sheet saved as CSV works. They check a preview before the import starts, then see how many rows were imported and the details of each error, fix those rows and import again.

## Create an import profile

A profile saves your import settings, so you can use them again for the next file.

1. Click **Import** in the main menu.
1. Click **Add profile** in the toolbar.
1. Enter a profile name and select what you want to upload:
    * Products only: **CsvProductImporter**.
    * Offers only, without changing product details: **CsvOfferImporter**.
    * Products and their offers together: **CsvProductOfferImporter**.
    * Data from Microsoft Dynamics 365, in its package format: **D365PackageImporter**.
1. Click **Download template** to get a sample CSV file. Then set the delimiter, the character that separates the columns in your file, for example, a semicolon or a comma.
1. Click **Save** in the toolbar.
1. Your profile appears in the list. Click it when your file is ready.

    ![Import](media/import-offers-products.png)

## Prepare your file

Fill in your products and offers using the columns from the template. If you work in Excel, save the sheet as CSV and check that its delimiter matches the one in your profile.

## Upload the file and start the import

1. Open your profile, then upload the CSV file or enter its URL.
1. Click **Preview** to see the first rows of your file, up to 10. Check that the values are in the right columns.
1. Click **Start import**.

## Check the results and fix errors

During the import, you see its progress. The results show how many lines were read, how many items were imported, and how many were skipped, with a description of each error.

1. If the results include a link to an error report, download it. Each line shows the error next to the original row.
1. Correct those rows in your file.
1. Click **New run** in the toolbar, upload the corrected file, and start the import again.

By default, an import stops after 50 errors.

New products go live after the marketplace operator approves them. If an imported product is still a draft, open it and click **Submit for approval**.

![Readmore](media/readmore.png){: width="25"} [Product approval process](../Operator-portal/marketplace-products.md#approve-product)

![Readmore](media/readmore.png){: width="25"} [Data Import for developers](/platform/developer-guide/latest/Fundamentals/Data-Import/01-main-concept/)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../offers">← Offers</a>
    <a href="../rating-and-reviews">Rating and reviews →</a>
</div>