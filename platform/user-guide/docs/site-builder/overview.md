# Overview

The **Site Builder** module is the designer for the Frontend. In it, you build store pages from ready sections, change the product and category templates, and set the header, footer, colors, and fonts. A live preview of the real Frontend shows each change. Changes stay drafts until you publish them.

The designer is a Vue application. It runs inside the Admin Shell and can also open as a standalone page in full view.

![The Site Builder designer](media/switch-after-migration.png){: style="display: block; margin: 0 auto;" }

## Site Builder and Page Builder

Site Builder replaces [Page Builder](../page-builder/overview.md). It uses the same database tables and the same `builder:*` permissions, so pages, drafts, and roles carry over when a store moves. The two modules cannot be installed together.

Page Builder is in maintenance: it gets bug fixes and security fixes only. New features go into Site Builder. Each store chooses when to move:

* To move now, see [Switching from Page Builder](switch-from-page-builder.md).
* To keep Page Builder for a while, see [Staying on Page Builder](stay-on-page-builder.md).

## Key features

Site Builder provides:

* **Pages and templates.** Create content pages and change the templates of product, category, and other pages. Each page has a status: Draft, Pending, Active, or Archived.
* **Sections.** Build a page from ready sections, such as a banner, a text block, a product list, breadcrumbs, or a page heading. Developers add their own sections as [plugin sections](plugin-sections.md).
* **Shared header and footer.** Edit the header and the footer once for every page of the store.
* **Theme.** Set the logos, colors, fonts, styles, and menus of the store. See [Theme](theme.md).
* **Editing together.** Two people can edit the same page at the same time. See [Editing a page together](collaborative-editing.md).
* **Version history.** Review earlier versions of a page or the theme and restore one. Version history needs the platform connected to GitHub.
* **Multilanguage.** Keep a page in several languages. The designer itself follows the Admin Shell language. See [Designer language](designer-language.md).
* **AI agents.** Let an AI agent edit pages, sections, templates, and the theme through MCP tools, with a person approving what goes live. See [AI agents](ai-agents.md).
* **Custom sections.** Have an AI agent build a new section type for your store without a new version of the Frontend. See [Custom sections](custom-sections.md).

For the designer layout and the everyday tasks, see [Designer](designer.md).

## Requirements

The features described in this section need:

| Component | Version |
| --- | --- |
| **Site Builder** module | 3.1004.0 and higher. |
| Frontend | 2.64.0 and higher, with `site_builder_enabled` set to `true` in **client-app/config/settings_data.json**. |

Version 2.64.0 of the Frontend turns `site_builder_enabled` on by default. Release notes are available on GitHub for [vc-module-site-builder](https://github.com/VirtoCommerce/vc-module-site-builder/releases) and [vc-frontend](https://github.com/VirtoCommerce/vc-frontend/releases).

## Installation

To install Site Builder:

1. Update the Frontend to version 2.64.0 or higher.
1. In the Admin Shell, open **Modules**, uninstall **Page Builder** if it is installed, and install **Site Builder**.
1. Restart the platform.

A store that used Page Builder also moves its page headings and breadcrumbs to sections. Follow [Switching from Page Builder](switch-from-page-builder.md) for the full procedure. The setup reference for administrators (preview, GitHub connection, backup) is in the [module documentation on GitHub](https://github.com/VirtoCommerce/vc-module-site-builder/tree/dev/docs).

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../page-builder/settings">← Page Builder settings</a>
    <a href="../switch-from-page-builder">Switching from Page Builder →</a>
</div>
