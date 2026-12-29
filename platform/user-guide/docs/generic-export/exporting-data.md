# Data Export 

Once the user gets access to the data export functionality, they can use the **Generic Export** module for exporting data.

To start the data export:

1. Click **Generic export** in the main menu to open the **Export settings** blade.

1. Click **Select object type** to select one data type you want to export:

    * Catalog related data:

        * Catalog product data with related objects. Supports JSON and CSV.
        * Catalog data with related objects. Supports JSON.
        * Prices without related objects.

    * Pricing related data:

        * Price list assignment.
        * Price lists.

1. Click **Select provider** to select an export provider from a dropdown:

    * JSON.
    * CSV.

    !!! note
        Tabular providers (e.g. CSV provider) are unavailable for exported types which do not support tabular export.

    ![Export data](media/generic-export-path.png)

1. Click **Select data for export** to check the required items, then click **OK**. [Advanced filtering](advanced-filtering.md) is available. 

    ![Properties](media/select-properties.png){: style="display: block; margin: 0 auto;" }

    !!! note 
        Some data sources do not support export of specific selected entities. Use filter to limit the exported data set.

    ![Data for export](media/select-data-for-export.png){: style="display: block; margin: 0 auto;" width="500"}

1. Click **Select properties** to specify the properties to be included into the export file, then click **OK**.

1. In the **Export settings** blade, click **Start** to start data export. The export progress is displayed in the new blade.

Once the export process is finished, a link to the export file is displayed, allowing the user to access and download the exported file. To download it, the user needs the **export:download** or **platform:export** permission.

If some records cannot be exported, with Export module 3.1011.0 and higher the result lists the first 100 errors and the total number of the remaining ones.

![Readmore](media/readmore.png){: width="25"} [Exported file names and deletion of old files](settings.md#exported-file-names)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Generic Export module overview</a>
    <a href="../advanced-filtering">Advanced filtering →</a>
</div>