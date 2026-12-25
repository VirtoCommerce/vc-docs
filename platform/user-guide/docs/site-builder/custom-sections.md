# Custom Sections

A custom section is a section type that an [AI agent](ai-agents.md) builds for your store. You describe the block you need, and the agent writes its layout, styles, and settings. The new type becomes part of the store's theme. You can place it on any number of pages, each time with its own texts, and it goes live without a new version of the Frontend.

Use it when no built-in section fits, for example, for a volume pricing block or a delivery countdown. Custom sections use the store's palette and follow its dark theme.

!!! note
    Custom sections are available in the **Site Builder** module version 3.1003.0 and higher with Frontend version 2.63.0 and higher. The agent works through the **MCP** module version 3.1001.0 and higher.

## Prerequisites

Before building a custom section, make sure you have:

* An agent connected to Site Builder. See [AI agents](ai-agents.md#setup).
* A role with the `builder:read`, `builder:create`, `builder:update`, `builder:theme`, and `builder:publish` permissions. Without `builder:theme`, the agent does not see the tools for custom sections.
* The store opened in the [designer](designer.md) at least once. The designer sends the list of available building blocks to the Platform. Without it, a custom section cannot be saved.
* Another person who can approve the publication. See [Approve change](ai-agents.md#approve-change).

!!! note
    Site Builder saves theme drafts as files with the `.json-draft` extension. If the platform limits file extensions, ask your administrator to add `.json-draft` to the whitelist. Otherwise, a custom section cannot be saved.

## Create custom section

To create a custom section and place it on a page:

1. Describe the block to the agent. Say what it shows, how it behaves, and which texts must be editable. For example, "Create a Volume pricing section: four price tiers and a badge for the biggest saving".
1. Review the dry run. The agent shows the settings of the new type, with errors and warnings. Nothing is saved yet.
1. Confirm. The agent saves the type as a theme draft. Customers do not see it.
1. Ask the agent to place the section on a page, or place it yourself in the [designer](designer.md): click **Add section** and select it under **Custom sections**.

    ![Custom sections in Add section list](media/custom-sections-picker.png){: style="display: block; margin: 0 auto;" }

1. Select the section and fill in its settings, as for any other section.
1. Check the preview. It shows draft types too. Look at the phone and tablet sizes and at the dark theme.

Until the type is published, the section list marks it **Not published**:

![Custom sections not published yet](media/custom-sections-not-published.png){: style="display: block; margin: 0 auto;" }

## Publish custom section

A custom section goes live in two steps, because the type belongs to the theme and its texts belong to the page:

1. Publish the theme. All theme drafts of the store go live together, not only the new type. See [Publish theme](theme.md#publish-theme).
1. Publish the page.

You can publish in the designer or ask the agent. A publication requested by an agent waits for approval.

![Custom section on Frontend](media/custom-section-on-frontend.png){: style="display: block; margin: 0 auto;" }

!!! warning
    If you publish the page before the theme, the Frontend shows nothing in place of the custom section. Before publishing, ask the agent whether the page is ready. It names the sections whose type is not published.

## Change custom section

Ask the agent to change the type, for example, "Move the badge under the text on phones". The change applies to every page that uses the type once you publish the theme. Until then, customers see the earlier version.

Keep in mind that:

* If a setting is removed or renamed, the pages lose the values they hold in it.
* A page that leaves a setting empty shows the default value of the type.
* To change the texts on one page only, edit the section on that page, not the type.
* Discarding the draft of a type that was never published deletes the type permanently.

## Limits

Site Builder checks each custom section when it is saved and when the theme is published. A section that breaks a rule is refused, and the message names the rule. A custom section cannot:

* Run scripts or contain form fields.
* Use images from outside the **Assets Library** of the store.
* Stay fixed over the page or change anything outside its own area.
* Be placed in the header or the footer.

The rules for the template, the styles, and the settings are in [Custom section types](/platform/developer-guide/latest/Extensibility/cms-integrations/SiteBuilder/custom-section-types) in the developer guide.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../ai-agents">← AI agents</a>
    <a href="../../pages/overview">Virto Pages overview →</a>
</div>
