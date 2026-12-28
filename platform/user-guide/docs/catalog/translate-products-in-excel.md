# Translate Products in Excel

With the **vc-translate** command-line tool, you can translate product texts in Excel instead of editing products one by one. The tool exports the texts of a catalog to a workbook, translators fill in the translations, and the tool imports them back.

The tool exports:

* Product names.
* Product descriptions, one row per description type.
* Multilanguage properties, except dictionary properties. A property with several values has one row per value.

Values that a variation inherits from its main product are translated once, on the main product.

## Prerequisites

Before translating a catalog, make sure you have:

* The target languages added to the catalog. The default language of the catalog is the source language, and the tool never changes it.
* An [API key](../security/api-key.md) of a user with the `catalog:read` permission. To import translations, the user also needs `catalog:update`.
* .NET 8 runtime or higher on the computer where you run the tool. Translators need only Excel.
* **vc-translate** 0.1.0 or higher. It is tested with Platform 3.1096 and the Catalog module 3.1051.

## Install tool and sign in

To install the tool:

1. Run in a terminal:

    ```bash
    dotnet tool install -g VirtoCommerce.Translate
    ```

1. Sign in with the address of your back office:

    ```bash
    vc-translate login --url https://admin.example.com
    ```

1. Paste the API key and press **Enter**. The key is not shown while you type.

The tool checks the key, saves it in the credential store of your operating system, and remembers the address. To remove the saved key, run `vc-translate logout`.

If you work with several platforms, sign in to each of them. The commands use the address of the last sign-in. Add `--url` to choose another one.

!!! note
    In scripts, set the `VC_URL` and `VC_API_KEY` environment variables instead of signing in.

## Export texts

To export the texts:

1. Find the name of the catalog and, if you need only a part of it, the category:

    ```bash
    vc-translate catalogs
    vc-translate categories --catalog "My Catalog"
    ```

1. Run the export. For example, this command exports one category with its subcategories to German and French:

    ```bash
    vc-translate export --catalog "My Catalog" --category "Tires" --include-subcategories --languages de-DE,fr-FR
    ```

1. Send the created XLSX file to the translators.

The following options limit the export:

| Option | Description |
| --- | --- |
| `--category` | Products of a category, set by its ID, code, or path. You can repeat the option. |
| `--include-subcategories` | Also the products of all child categories. |
| `--exclude-category` | Leaves out a category and its child categories. |
| `--include-variations` | Also the variations of each product. |
| `--sku`, `--sku-file` | Specific products, set by code or by a text file with one code per line. |
| `--languages` | Target languages. By default, all catalog languages except the default one. |
| `--fields` | Kinds of text: `name`, `description`, `properties`. By default, all three. |
| `--status missing` | Only the texts that have no translation in at least one of the selected languages. |
| `--split-by-language` | A separate file for each language. |
| `-o` | Name of the file or folder for the result. |

![Readmore](media/readmore.png){: width="25"} [All commands and options](https://github.com/VirtoCommerce/vc-translate#command-reference)

## Translate workbook

Work on the **Translations** sheet. Each row is one text of one product, and each target language has its own **Translation** column. Type only in these columns. The other columns are locked.

| In translation cell | Result after import |
| --- | --- |
| Text | The text is saved as the translation. |
| Empty | The current translation is kept. |
| `[DELETE]` | The current translation is removed. Other languages do not change. |

Follow these rules:

* Do not rename, move, add, or delete columns and sheets. You can filter rows.
* If **Field Type** is **Html**, translate the text between the tags and keep the tags. Scripts, `iframe`, `style`, and event attributes such as `onclick` are rejected.
* If a property has several values, for example `property:Features[1]` and `property:Features[2]`, translate them in order without gaps. To delete values, start with the last one.
* Save the file in the XLSX format with the same name.

## Import translations

First, check the file without changing the catalog:

1. Run the import with the `--dry-run` option:

    ```bash
    vc-translate import My-Catalog.xlsx --dry-run
    ```

1. Open the results file that appears next to the workbook. Its name ends with **.results.xlsx**.
1. Filter the **Action** columns by **Error** and **Stale**, and read the messages.
1. Fix the rows in the workbook and repeat the check if needed.
1. Run the import without `--dry-run`:

    ```bash
    vc-translate import My-Catalog.xlsx
    ```

The translations are saved, and the results file is updated. Rows with the **Error** or **Stale** action are left out. You can import the same file again: the texts that are already saved do not change.

The results file shows one of these actions for each text:

| Action | Description |
| --- | --- |
| Applied | The translation is saved. In a dry run, it will be saved. |
| Deleted | The translation is removed with `[DELETE]`. |
| Unchanged | The cell is empty, or its text equals the current translation. |
| Skipped | The text cannot be translated here. If a variation inherits it, translate it on the main product. |
| Stale | The source text or the translation was changed in the catalog after the export. |
| Error | The row cannot be saved. The message explains the reason. |

### Resolve stale rows

For stale rows, do one of the following:

* Export the products again and copy the translations that are still correct to the new file.
* If the translations in the file are correct, run the import with the `--accept-stale` option. It overwrites the changes made in the catalog after the export.

### Resume interrupted import

If the import stops before the end, run the same command with the `--resume` option. The products that are already saved are skipped. Do not edit the workbook before you resume.

## View translations on Frontend

The Frontend shows the translations after the products are indexed. If the **Catalog.Search.EventBasedIndexation.Enable** setting is on, this happens automatically. Otherwise, [run the indexation](managing-search-index.md) after the import.

## Troubleshooting

The table lists common messages and their solutions:

| Message | Solution |
| --- | --- |
| `The API key was not accepted` | Get a new key and sign in again. |
| `lacks the catalog:update permission` | Give the user of the key a role with the `catalog:update` permission. |
| `already exists. Use --force` | Choose another file name with `-o`, or add `--force` to overwrite the file. |
| `characters don't fit in an Excel cell` | Add `--format csv` to the export. If you edit the file in Excel, save it as **CSV UTF-8 (Comma delimited)**. Add `--catalog` to the import command. |
| `The file was exported from catalog X, not Y` | Import the file into the catalog it was exported from. |
| `is left from an interrupted import` | Add `--resume`, or delete the checkpoint file next to the workbook to start over. |

For other problems, run the command with the `--verbose` option. The tool writes a log file next to the workbook. The log does not contain the API key.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../export-catalog">← Exporting catalogs</a>
    <a href="../managing-categories">Managing categories →</a>
</div>
