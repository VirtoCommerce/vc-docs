# Settings

To configure Generic Export settings:

1. Click **Settings** in the main menu.
1. In the search field of the next blade, type **Generic Export** to find the settings related to the module.
1. Click **General**.
1. In the next blade, configure the template that will be used to generate exported file name. The default template is `export_{0:yyyyMMddHHmmss}`, where 0 is a date and the UTC time of file generation: 

    ![General settings](media/settings.png){: style="display: block; margin: 0 auto;" width="700"}

1. Click **Save** in the toolbar to save the changes.

Your modifications have been applied.

## Exported file names

With Export module 3.1010.0 and higher, a random part is added to the name made from the template, for example `export_20261215112713_7f3c9a1e5b2d4c6f8a0b1c2d3e4f5a6b.csv`. If an integration downloads exported files, make it use the URL from the export result instead of building the file name.

## Delete old export files

With Export module 3.1010.0 and higher, the module can delete old export files on a schedule. The deletion is off by default. We recommend that you turn it on.

| Setting | Default value | Description |
| --- | --- | --- |
| Delete old export files | Off | Deletes the export files that are older than the retention period. |
| Keep export files (days) | 7 | How long an export file is kept. |
| Schedule for deleting old export files | `0 3 * * *` | When the deletion runs, as a cron expression. |

Only files with the random part in the name are deleted. Delete the files created by earlier versions of the module manually.

!!! note
    Export files can contain customer and price data. Keep the export folder (`export` by default) out of public asset delivery, and do not allow anonymous access to its storage container.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../advanced-filtering">← Advanced filtering</a>
    <a href="../../loyalty/overview">Loyalty module overview→</a>
</div>