# Designer

The designer is where you build pages from sections, edit templates and the theme, and publish changes. This article describes the designer layout and the everyday tasks: working with pages, sections, templates, and version history.

## Open the designer

To make a page and open it in the designer:

1. In the Admin Shell, open **Sites**, select the store, and open the **Pages** tab.
1. Click **New page**.
1. Fill in **Name** and **Permalink**, the address of the page on the Frontend, for example, `/spring-sale`. Select a **Language** if the page is for one language only.
1. Click **Save**, then click **Edit in designer**. The page opens next to a live preview of the Frontend.

To open an existing page, click it in the **Pages** tab. If the designer shows no preview, ask your administrator to set up the preview as the [module documentation](https://github.com/VirtoCommerce/vc-module-site-builder/blob/dev/docs/admin/setup.md#set-up-the-preview) describes.

## Page list

The **Pages** tab of the store sorts the pages into views:

| View | Pages |
| --- | --- |
| **Draft** | Pages not published yet. |
| **Pending** | Published pages waiting for their **Start date**. |
| **Active** | Published pages shown on the Frontend. |
| **Archived** | Archived pages, or pages past their **End date**. |
| **All Pages** | All pages. |

**Archive**, in the row of a page or in its details, takes the page off the Frontend. It needs the `builder:delete` permission. An archived page cannot be edited, cloned, or brought back. To reuse it, click **Save content** in its details to download it as a file, then click **Load content** in the **Draft** view to open a new page from that file.

The toolbar of the **Pages** tab also opens **Shared components**, **Assets** (the store images and files), and **Move page settings** for a store that moves from Page Builder. See [Switching from Page Builder](switch-from-page-builder.md).

## Designer layout

The designer has three parts:

* On the left, three tabs:
    * **Sections** lists the sections of the page.
    * **Theme** edits the brand, colors, fonts, styles, and menus of the store. See [Theme](theme.md).
    * **Shared** lists the shared components.
* In the middle is the Frontend preview. The bar above it switches between the page and the [templates](#templates), and sets the preview size and the light or dark theme.
* On the right are the settings of what you select.

The toolbar holds the actions:

| Action | What it does |
| --- | --- |
| **Save** (Ctrl+S) | Keeps all your changes as drafts, including the theme parts you touched. Customers do not see drafts. |
| **Undo**, **Redo** | Takes back the last change, or brings it back. |
| **Publish** | Puts the draft of the page live. Theme drafts stay drafts. |
| **Publish theme** | Puts the theme drafts live, including templates, the header, and the footer. |
| **Unpublish** | Takes the page off the Frontend. Works only on a published page without draft changes. |
| **Discard all changes** | Throws saved drafts away and returns to the published version. |
| **Preview** | Opens the saved draft on the Frontend in another browser tab. |
| **Version history** | Shows earlier versions of the page, template, or theme. See [Version history](#version-history). |
| **Full view** | Opens the designer on its own, outside the Admin Shell. |

The status next to the preview shows where the page is: **Unsaved changes**, **Draft**, **Published**, or **Published · draft changes**.

**Publish** and **Publish theme** need the `builder:publish` permission. Without it, save your changes and ask someone who has the permission to publish them. If you close the designer with unsaved changes, it asks first.

When two people edit the same page, the designer merges their changes or asks which version to keep. See [Editing a page together](collaborative-editing.md).

## Work with sections

A page is a stack of sections, and some sections hold blocks. To build a page:

1. Under **Sections**, click **Add section** and select a section, for example, **Title**. If the list is long, type in **Search sections**.
1. Select a section in the list or in the preview. Its settings open on the right. If it holds blocks, they are listed there with **Add block**.
1. To change the order, drag a section or block in the list.
1. Open **More actions** on a section or block to **Duplicate**, **Copy**, **Paste**, **Hide**, **Show**, or **Remove** it. You can paste a copied section on any page of the site.
1. Click **Save**.

To change a heading or a label quickly, click the text in the preview and type over it. Press Esc or click outside the text to finish. Edit rich text, Markdown, links, and images in the settings on the right.

The heading and breadcrumbs of a page are the **Page heading** and **Breadcrumbs** sections. A page has one of each at most. The sections offered depend on the Frontend. Developers can add their own as [plugin sections](plugin-sections.md). Section names and settings appear in the [designer language](designer-language.md).

### Shared components

A shared component is a group of sections that several pages use. When you edit it, it changes on every page that uses it.

* Under **Shared**, click **Add to page** to place a component on the page, or **Edit** to open it.
* On a page, click **Detach** to replace a shared component with a copy of its sections that only this page uses.
* To save selected sections as a component, click **Select** above the section list, select the sections, and click **Save as shared component**.

Shared components go on pages only, not into templates.

## Page settings

Page settings hold the address of the page, its search listing, and who sees it when. Open them with the **Page details** icon in the row of the page in the **Pages** tab:

* **Permalink** is the address of the page on the Frontend.
* Turn **Visibility** off to show the page to registered users only. **User groups** and **Organization** limit the page to them.
* **Start date** is when the page becomes visible, and **End date** is when it becomes hidden.
* **Clone** copies the page.

The template and layout of a page are set in the designer, under **Page settings** at the top of the **Sections** list.

## Templates

A template holds the sections above and below a product, the product list of a category, or a content page. Template rules decide which template each page gets. For example, printers can get a template with a cartridge offer while other products keep the default one.

| Templates | Used by | Main section |
| --- | --- | --- |
| **Product templates** | Product pages. | **Product**: the product itself. |
| **Category templates** | Category pages. | **Product listing**: the products of the category, with filters and sorting. |
| **Page templates** | Content pages, including pages stored as files. | **Page content**: the sections of the page. |

Each kind has a **Default** template, which a page gets unless a rule selects another one. A template always keeps its main section. Templates and their rules need the `builder:templates` permission.

To work with templates:

1. Open any page in the designer.
1. Click the switcher at the left of the bar above the preview.
1. Select a template under **Product templates**, **Category templates**, or **Page templates**. To create one, click **Create template (copy of default)** under the kind you need.
1. Edit the template like a page and click **Save**.
1. To decide which pages get the template, click **Template rules** in the toolbar, add a rule, and check it with **Test**.
1. Click **Publish theme**. A template has no **Publish** of its own.

To return to the page, select it under **Pages** in the switcher.

### Delete template

Starting with Site Builder 3.1004.0, you can delete the templates you added, but not the **Default** ones. To delete a template:

1. Open the switcher and click the bin icon next to the template.
1. Confirm the deletion.

1. Click **Publish theme** to remove the template from the Frontend.

Until you publish the theme, the Frontend keeps using the template. In the switcher, it is crossed out and marked **Deleted**. Click **Bring back** next to it to restore its published version. Changes to the template that were not published are lost.

![Deleted template in switcher](media/template-deleted-bring-back.png){: style="display: block; margin: 0 auto;" }

!!! note
    * A template used by a template rule or a page is not deleted. The designer lists the rules and pages. Change them and try again. The exception is a template that the Frontend also has built in: it is deleted, and those rules and pages get the built-in one.
    * A template that was never published is deleted permanently at once.

## Version history

Version history keeps earlier versions of pages, templates, and the theme in a private GitHub repository of the site. It is available when the platform is connected to GitHub. If the toolbar shows **Enable history** instead of **Version history**, history is off for the site.

To bring back an earlier version:

1. Save or discard your unsaved changes.
1. Click **Version history**. The list shows the versions that changed what you have open, newest first. **Latest** marks the newest version, and **Published** marks the live one.
1. Click **Preview** on a version to see it. Click **Back to draft** to return.
1. Click **Restore** on the version and confirm.
1. Check the restored drafts, then click **Publish** for the page or **Publish theme** for templates and theme parts.

Nothing is lost: the restore is itself a version, so the drafts it replaced stay in the list. Each **Save**, publication, restore, and discard is a version too.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../stay-on-page-builder">← Staying on Page Builder</a>
    <a href="../collaborative-editing">Editing a page together →</a>
</div>
