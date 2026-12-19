# Switching from Page Builder

Move a platform from [Page Builder](../page-builder/overview.md) to Site Builder, which replaces it. The platform administrator, the Frontend developer, and a content manager who checks the pages afterwards each have a part. If you are not ready to move yet, see [Staying on Page Builder](stay-on-page-builder.md).

!!! note
    The **Move page settings** tool is available in the **Site Builder** module version 3.1004.0 and higher with Frontend version 2.64.0 and higher.

## What carries over

After the switch, you keep:

* **Pages.** Site Builder uses the Page Builder database tables as they are, so every page, draft, and published version is there after the switch.
* **Roles.** The permissions are the same `builder:*` ones.
* **Settings.** Settings saved in the Admin Shell are copied once, on the first start of Site Builder.
* **Page headings and breadcrumbs.** They move to sections with a tool in the Admin Shell. See [Step 4](#step-4-move-page-headings-and-breadcrumbs-to-sections).

The two modules cannot be installed together. The platform refuses to load Site Builder next to Page Builder.

## Before you start

Prepare the following:

* **Platform version.** Check the version that the [module requirements](https://github.com/VirtoCommerce/vc-module-site-builder/blob/dev/docs/admin/setup.md#requirements) name.
* **Backup.** Back up the platform database and the content storage. See [Backup](https://github.com/VirtoCommerce/vc-module-site-builder/blob/dev/docs/admin/backup.md).
* **Permissions.** Installing modules needs a platform administrator. Moving page headings needs `builder:update` and `builder:publish`, and `builder:read` in the store.
* **A quiet moment.** Moving page headings changes published pages in place, so customers see the change at once. Ask editors not to edit pages while the move runs.

## Step 1. Update the Frontend

Update every Frontend that shows the store to version 2.64.0 or higher. A fork of vc-frontend merges it. See [If your Frontend is a fork](#if-your-frontend-is-a-fork-of-vc-frontend).

Version 2.64.0 reads the published theme from the platform, answers the designer preview, and has the **Breadcrumbs** and **Page heading** sections that Step 4 needs.

If several Frontends show one store, for example, one deployment per region, update all of them. A Frontend that is not updated shows pages without headings or breadcrumbs after Step 4.

The updated Frontend can go live before the platform changes. Until the store has a Site Builder theme, it looks and works as before.

## Step 2. Replace the module

To replace the module:

1. In the Admin Shell, open **Modules**, uninstall **Page Builder**, and install **Site Builder**.
1. Restart the platform.

On its first start, Site Builder copies the Page Builder settings to its own names, once, in a background job:

* The global settings `StoreUrl`, `StorePreviewPath`, and `OzAgentUrl`.
* The store settings `PreviewUserIds`, `GitContentEnabled`, and `GitContentRepository`.
* The saved GitHub App connection.

A setting that already has a Site Builder value keeps it.

## Step 3. Open the designer once in each store

In the Admin Shell, open **Sites**, select the store, open the **Pages** tab, and open any page. The designer loads the Frontend in its preview and saves the list of sections the Frontend offers. Step 4 relies on that list, so do this after the Frontend update.

## Step 4. Move page headings and breadcrumbs to sections

Page Builder keeps the heading (H1) and breadcrumbs of a page in the page settings **Page Header / H1** and **Hide Breadcrumbs**. In Site Builder, they are the **Page heading** and **Breadcrumbs** sections, which an editor places and edits like any other section. Once the store has a Site Builder theme, the Frontend draws breadcrumbs only from a section, so a page that is not moved loses them.

Before the move, the page settings appear as template items and the page holds only its content section:

![Page before the move](media/switch-before-migration.png){: style="display: block; margin: 0 auto;" }

The **Move page settings** tool moves the old settings into the sections, so every page looks the same before and after. The store administrator runs it from the page list, one store at a time, as a background job:

1. Open **Sites**, select the store, and open the **Pages** tab. A banner above the page list offers to check the pages. Click **Move page settings** in the banner or in the page list toolbar to open the tool.
1. Click **Check**. The check is a dry run and changes nothing. It reads every page and reports, page by page, what a move would do, with a total for each outcome. Use the filter to see the pages that will change or were skipped, and why.
1. Fix what you can among the [skipped pages](#what-the-move-leaves-as-it-is) and check again.
1. Click **Move pages** and confirm. The confirmation says how many published pages will change for customers right away. You can close the panel: the run goes on, and the panel shows its progress when you come back.
1. When the tool reports that the pages are moved, open a few of them on the Frontend and in the designer. A moved page has a **Breadcrumbs** section and a **Page heading** section at the top.

![Page after the move](media/switch-after-migration.png){: style="display: block; margin: 0 auto;" }

The move changes both the draft and the published version of every database page, each from its own content, so nothing has to be published again. It also changes pages and blog articles stored as files. If the store keeps its pages in the repository the platform created on GitHub, each change is committed to the base branch and the live copy is updated.

A page with no name gets its heading as its name, because the Frontend names such a page by its heading.

Scripts can run the tool through `api/site-builder/page-settings-migration`: `GET` for the state, `GET …/documents` for the report, `POST` to check (`dryRun=true`) or move, and `POST …/rollback` to roll back.

### What the move leaves as it is

The report gives a reason for each skipped page:

| Reason in the report | What to do |
| --- | --- |
| An editor has an unpublished draft of this page. | Publish or discard the draft, then check again. |
| The page has changes in the repository that are not live yet. | Publish the page, then check again. |
| The page was edited during the run. | Check again. The next move picks it up. |
| The page is in a repository connected manually, which its own CI deploys. | The tool does not change such pages. Move the heading and breadcrumbs in that repository yourself. |
| The store keeps its pages in git, and its repository cannot be used now. | Check the GitHub connection, then check again. |
| The page has no content, its content is not valid JSON, or the heading in the page settings is not text. | Open the page in the designer and fix it, or leave it. |

The move skips archived versions. The report lists neither them nor pages that exist only on an editor's branch.

The move also skips the theme file **content/templates/product.json**, which the Frontend has not read since version 2.10.0. The report names it. If you want that product template, rebuild it in the designer.

### Rolling back the move

**Roll back** restores the pages of every move since the last rollback, from a backup the tool made before it changed them. The confirmation lists how many documents it restores, how many published pages change for customers, and how many it leaves as they are.

The rollback leaves a page as it is, and reports it, when the page was edited after the move or its page group moved to another store. You can run a rollback that failed or was interrupted again.

### After the move

Keep in mind:

* Pages start with a **Breadcrumbs** section when they are made as a blank page with **New page**, as a language version without a copy, or by an AI agent.
* A copy, an import, or a version restored from history keeps the settings of its source. If the source is from before the move, the page shows no heading or breadcrumbs on the Frontend. Run the move again.
* Pages stored as files, and pages created before the designer saved the Frontend sections, do not get the sections when created. Run the move right after the update, and again if such pages appear.

On a test platform, a move of 3,000 pages took about 2.5 minutes, and its rollback took a similar time.

## Step 5. Check the Frontend

To finish:

* Open a few moved pages on every Frontend that shows the store. Each has its heading and breadcrumbs as before.
* In the designer, edit a page, click **Save**, check the draft in the preview, then click **Publish**.

## Only if it applies to you

Each part below applies to some platforms only. Skip the parts whose heading does not describe your platform.

### Frontend has site_builder_enabled set to false

If you set `site_builder_enabled` to `false` in **client-app/config/settings_data.json**, set it back to `true` in Step 1. With it off, the designer says the Frontend does not support it.

### Frontend forbids being shown in a frame

The designer shows the Frontend in a frame, as the Page Builder designer did, so a Frontend that worked with Page Builder needs nothing here. To check the headers of the Frontend and allow the platform, see [Set up the preview](https://github.com/VirtoCommerce/vc-module-site-builder/blob/dev/docs/admin/setup.md#set-up-the-preview).

### Log says the configuration forces Page Builder settings

After Step 2, the platform log may say that the configuration forces Page Builder settings, which do not apply to Site Builder, followed by each key and the key to rename it to.

These are settings forced in configuration under `VirtoCommerce:Settings:Override`, which the Admin Shell shows as read-only. Values saved in the Admin Shell are not affected: Step 2 copies them. Site Builder settings have names of their own, so forced values do not apply until you rename the keys:

| Page Builder setting name | Site Builder setting name |
| --- | --- |
| `VirtoCommerce.PageBuilderModule.General.StoreUrl` | `SiteBuilder.General.StoreUrl` |
| `VirtoCommerce.PageBuilderModule.General.StorePreviewPath` | `SiteBuilder.General.StorePreviewPath` |
| `VirtoCommerce.PageBuilderModule.General.OzAgentUrl` | `SiteBuilder.General.OzAgentUrl` |
| `VirtoCommerce.PageBuilderModule.Store.PreviewUserIds` | `SiteBuilder.Store.PreviewUserIds` |
| `VirtoCommerce.PageBuilderModule.Store.GitContentEnabled` | `SiteBuilder.Store.GitContentEnabled` |
| `VirtoCommerce.PageBuilderModule.Store.GitContentRepository` | `SiteBuilder.Store.GitContentRepository` |

For example, `VirtoCommerce:Settings:Override:CurrentValue:Global:VirtoCommerce.PageBuilderModule.General.StoreUrl` becomes `VirtoCommerce:Settings:Override:CurrentValue:Global:SiteBuilder.General.StoreUrl`.

The keys are in **appsettings.json**, in environment variables, or in the secret store they come from, such as Azure App Service configuration, Kubernetes secrets, or Azure Key Vault. Rename them together with Step 2 to avoid a gap.

### Log warns about Page Builder configuration names

After Step 2, the platform log may say that Site Builder read Page Builder configuration names, which are deprecated. Nothing is broken: Site Builder still reads these names. Rename them before a future version stops reading them:

| Page Builder name | Site Builder name | Who has it |
| --- | --- | --- |
| `PageBuilder:GitContent` | `SiteBuilder:GitContent` | Stores whose pages are kept on GitHub. |
| `PageBuilder:ThemeSnapshot` | `SiteBuilder:ThemeSnapshot` | Platforms that changed the theme cache time or size limits. |
| Connection string `VirtoCommerce.PageBuilderModule` | `VirtoCommerce.SiteBuilder` | Platforms that keep the Page Builder tables in a database of their own. |

### File extensions whitelist lists extensions

Add `.json-draft` and the extensions of the store images and fonts, as [Install](https://github.com/VirtoCommerce/vc-module-site-builder/blob/dev/docs/admin/setup.md#install) describes. Without `.json-draft`, every theme draft save fails.

### Log says the GitHub App connection could not be copied

This happens when the data protection keys of the server were not kept between deployments. Connect the GitHub App again: in the Admin Shell, on the **Sites** panel, click the **History on** or **Set up history** widget, then click **Set up again**. See [Connect GitHub](https://github.com/VirtoCommerce/vc-module-site-builder/blob/dev/docs/admin/github.md).

## What to tell editors

Share the following with content managers:

* Where the designer is and how to work in it. See [Designer](designer.md).
* The heading and breadcrumbs of a page are the **Page heading** and **Breadcrumbs** sections, not page settings.
* **Save** keeps a draft that the preview shows, and **Publish** puts it live. The theme is published as a whole, with **Publish theme**. See [Theme](theme.md).
* Version history needs the platform connected to GitHub.

## If your Frontend is a fork of vc-frontend

A fork needs the same changes as vc-frontend 2.64.0: the theme snapshot, preview protocol 2, and the **Breadcrumbs** and **Page heading** sections. Merge upstream vc-frontend 2.64.0 or higher into the fork. The `merge-upstream` skill of the [vc-frontend plugin](https://github.com/VirtoCommerce/ai-tools/tree/main/plugins/vc-frontend) does the merge.

The merge brings breaking changes for forks:

* The page types `IPageTemplate` and `IPageContent` become `IThemePageDocument` and `IThemeItem` from `@/core/theme-snapshot`. Every block needs a `type`, so the fork's own **config/product-default.json** and **config/product_b2c.json** need `"type"` on every block.
* `getBlockType` is removed, and `getBuilderOrigin` moves to `@/core/theme-snapshot`. `isPreviewMode` is not exported. Use `isDesignerPreview()`.
* The palette in `#vc-theme-variables` is set through the CSSOM, so the element's `textContent` is empty. Code that copies the page styles as HTML, such as a print window, takes the palette from `getThemeVariablesCss()`.
* The B2C layout of the product page comes from `variationsLayout` on the `product-info` section of the template. The fork's own **config/product_b2c.json** needs `"variationsLayout": "b2c"`.

The fork's own components cannot be edited in the designer until they are sections. See [Plugin sections](plugin-sections.md) and the [section schemas](https://github.com/VirtoCommerce/vc-module-site-builder/blob/dev/docs/schemas.md) in the module documentation.

## Going back to Page Builder

To return to Page Builder:

1. Click **Roll back** in the **Move page settings** tool in each store first, so pages get their heading and breadcrumbs back in the page settings that Page Builder reads.
1. In **Modules**, uninstall **Site Builder**, install **Page Builder**, and restart the platform.
1. Set `"site_builder_enabled": false` in **client-app/config/settings_data.json** of the Frontend.

Site Builder keeps its own settings. If you switch to it again later, it uses them and does not copy the Page Builder settings again.

## Troubleshooting

The table lists common problems after the switch:

| What you see | Why, and what to do |
| --- | --- |
| The designer says the Frontend does not support it. | The Frontend in the preview is older than 2.64.0, or `site_builder_enabled` is off there. See [Step 1](#step-1-update-the-frontend). |
| The preview stays blank, and the browser console says the page refused to be framed. | The `Content-Security-Policy` or `X-Frame-Options` header of the Frontend forbids the platform site. Allow it. |
| **Check** says the Frontend does not have the sections yet. | Update every Frontend that shows the store, open the designer once ([Step 3](#step-3-open-the-designer-once-in-each-store)), then check again. |
| Every theme draft save fails. | Add `.json-draft` to the file extensions whitelist. |
| Version history or publishing through GitHub stopped working. | The GitHub App connection could not be copied. Connect the GitHub App again. |
| A setting forced in configuration does not apply. | Rename its key from the Page Builder name to the Site Builder name. |
| A page shows no heading or breadcrumbs. | It was restored, copied, or imported from before the move, or the move skipped it. Run **Check** and **Move pages** again. |

<br>

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Overview</a>
    <a href="../stay-on-page-builder">Staying on Page Builder →</a>
</div>
