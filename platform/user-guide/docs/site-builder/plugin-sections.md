# Plugin Sections

Frontend plugins can add their own section and block types to Site Builder. A plugin's section types appear in the designer next to the built-in ones, so you place them on pages the same way. This article explains:

* [How to add a plugin section to a page.](#add-plugin-section)
* [What happens to plugin sections when the plugin is turned off.](#sections-of-turned-off-plugin)

!!! note
    Plugin sections are available in the **Site Builder** module version 3.1004.0 and higher with Frontend version 2.64.0 and higher.

## Add plugin section

When a plugin is installed and turned on, the Frontend sends its section types to the designer. They appear in the **Add section** list together with the built-in sections:

1. In the **Sections** panel, click **Add section**.
1. Select the plugin's section, for example, **Promo banner**.

    ![Plugin section in Add section list](media/plugin-add-section.png){: style="display: block; margin: 0 auto;" }

1. Fill in the section settings and click **Save**.

    ![Plugin section on page](media/plugin-section-placed.png){: style="display: block; margin: 0 auto;" }

!!! note
    * A template that limits its section types, such as the product page, offers a plugin section only if the plugin allows that template.
    * The plugin decides who it is shown to. In the designer, this is checked for the preview session, not for the customer you preview.

The **Add section** list is available as soon as the designer opens, before the preview loads. The designer uses the section types last sent by the Frontend until the preview sends the current ones.

A plugin declares its section types in its **plugin.config.ts** file. For more information about Frontend plugins, see [Module Federation](/storefront/developer-guide/latest/modules-architecture/module-federation).

## Sections of turned-off plugin

When a plugin is turned off or removed, its section types leave the Frontend. The sections you already placed stay on pages and in theme files, but the Frontend shows nothing for them.

The designer marks such a section with the **Not in this storefront** badge and explains why it shows nothing. Site Builder keeps the section as it is when you save or publish, so you get it back when the plugin is turned on again.

![Section of turned-off plugin](media/plugin-not-in-storefront.png){: style="display: block; margin: 0 auto;" }

What you can do with such a section depends on where it is:

| Where | What you can do |
| --- | --- |
| On a page | Move or remove the section. The settings panel explains why the section has no settings. |
| In a template, the header, or the footer | Move or remove the section. You cannot duplicate, hide, add, or paste it. Known blocks inside it remain editable. |

A new template created from another one leaves out sections and blocks whose types the Frontend does not have.

<br>

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../theme">← Theme</a>
    <a href="../designer-language">Designer language →</a>
</div>
