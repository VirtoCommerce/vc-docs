# AI Agents

You can work on the pages, templates, and theme of a store from an AI agent, such as Claude or ChatGPT, through the [MCP module](https://github.com/VirtoCommerce/vc-module-mcp). Site Builder adds its tools to the Admin Shell MCP endpoint, **/admin/mcp**. The tools serve two kinds of work:

* **Content author**, a marketer or a content manager: landing pages, content pages, translations, SEO, and who sees a page.
* **Site designer**, who owns how the site looks: product, category, and page templates, the rules that select a template, the header, the footer, the brand, the palette, and the styles.

The agent works as the signed-in user, with the permissions and stores of that user. It goes through the same checks as the designer: page and theme validation, drafts, and version history.

This article is a short guide for users. The full list of tools, resources, and setup options is in the [module documentation on GitHub](https://github.com/VirtoCommerce/vc-module-site-builder/blob/dev/docs/ai-agents.md).

## Safeguards

Changes made by an agent are protected:

* **Dry run.** Every change has a dry run that shows what it would do without changing anything.
* **Approval.** Publishing a page or the theme waits for the approval of a second person. So does changing what a published page or a menu shows, or who sees a page. Customers see nothing an agent publishes until it is approved.
* **Confirmation.** Restoring a version and discarding a draft ask the user to confirm.
* **Store scope.** The agent sees only the tools that the permissions of the user allow, in the stores the user has access to. Every tool needs `builder:read` in the store it works in.
* **No delete tools.** Deleting or archiving pages, deleting shared components, and deleting menus stay with people in the Admin Shell.

## Work with an agent

To start:

1. Ask your administrator for the connection address. ChatGPT and some other agents also need a client ID.
1. Add the address to your agent and sign in with your Admin Shell account.
1. Ask in plain words, for example, "Make a landing page for the winter sale from this brief" or "Which pages have no German translation?".

When a change waits for approval, ask someone who approves changes. An agent cannot take a file from your computer: upload the file to the **Assets Library** of the store first, and the agent finds it there.

### Ready requests

Agents that show the prompts of a connector list the ready requests. Review prompts change nothing and ask before any action.

| Prompt | For | What it does |
| --- | --- | --- |
| `weekly_content_review` | Content author. | Shows what waits for publication, what changed this week, and what is missing, with a short action list. |
| `launch_landing_page` | Content author. | Turns a brief into a landing page draft, with its preview and publication check. |
| `translate_site` | Content author. | Finds missing and outdated translations of a language and translates them once you agree. |
| `review_template_rules` | Site designer. | Shows which template each kind of page gets, and rules that never apply. |
| `rebrand_site` | Site designer. | Builds the palette from a brand color, then sets logos, fonts, styles, the header, the footer, and their menus. |
| `design_custom_section` | Site designer. | Turns a description into a custom section type and places it on a page. |
| `review_theme_release` | Site designer. | Lists every draft that publishing the theme would take, who changed it, and what blocks it. |
| `review_site_change` | Approver. | Shows what a requested change would do and what to check before approving. |

## Tools

The tools are grouped by what they work on:

| Group | What the agent can do |
| --- | --- |
| Orientation and search | Get an overview of a store, search pages, templates, assets, menus, shared components, and saved versions. |
| Analysis | Get a preview link to a draft, find missing translations and SEO, and check what a publication would put live. |
| Pages | Create pages, edit page drafts and settings, link language versions, publish and unpublish pages, restore versions, and discard drafts. |
| Templates and rules | Create, edit, and delete alternate templates, and add, change, reorder, enable, or disable template rules. |
| Theme | Edit the header, footer, brand, palette, fonts, and styles, upload images and fonts, change menus, and publish the theme. |
| Custom section types | Create a custom section type from an HTML template, its CSS, and its settings, and replace it later. Pages place it like any other section. |
| Shared components | Create shared components and change their content or name. |
| Bulk changes | Change one section on every page that matches a filter, and translate many pages at once. |

Bulk edits and translations run as background jobs, so they need the **Background Jobs** module. You can follow and cancel them on the [background jobs](../admin-shell/background-jobs.md) screen. Publishing the theme is refused when the palette or section colors fall below WCAG 2.2 AA contrast.

Custom section types appear in the designer under **Custom sections** in **Add section**. A custom section type is part of the theme and goes live with **Publish theme**.

## What agents cannot do

The following stays with people in the Admin Shell on purpose:

* Delete or archive pages, delete shared components, and delete menus.
* Promote content to the production branch of the store repository.
* Overwrite or delete assets, or upload anything other than an image or a font file.
* Write free CSS into the theme.
* Connect a store to GitHub.
* Preview the Frontend as a customer.

## Setup

An administrator sets up the connection:

1. In **Modules**, install **Site Builder**, the **MCP** module, and **Background Jobs**. Without the MCP module, Site Builder serves no tools.
1. Open the MCP endpoint in **appsettings.json** and restart the platform.
1. Give the content author and the site designer roles with the `builder:*` permissions their work needs.
1. Give the `mcp:approve` permission to a role other than the people who ask for changes. Approvers review requests in **Agent approvals**.

Claude Code, Claude Desktop, and claude.ai register themselves and need no OAuth application. ChatGPT, VS Code, and other agents need an OAuth application in **Security** > **OAuth applications**. For the configuration keys, the permission of each tool, and production setup, see the [module documentation](https://github.com/VirtoCommerce/vc-module-site-builder/blob/dev/docs/ai-agents.md).

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../designer-language">← Designer language</a>
    <a href="../../pages/overview">Virto Pages overview →</a>
</div>
