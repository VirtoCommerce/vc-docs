# Theme

A theme holds what every page of the store shares. With a theme, a store gets a brand's look without a separate copy of the Frontend code. The theme includes:

* [Brand: logos and favicon.](#brand)
* [Colors.](#colors)
* [Fonts and styles.](#fonts-and-styles)
* [Menus.](#menus)
* The header, the footer, and [templates](designer.md).

You edit the theme in the designer on the **Theme** tab, from any page. Theme changes reach customers only after you [publish the theme](#publish-theme). An [AI agent](#restyle-store-with-ai-agent) can change the same parts through the Site Builder tools.

!!! note
    Fonts, styles and menus of a theme are available in the **Site Builder** module version 3.1004.0 and higher with Frontend version 2.64.0 and higher.

The **Theme** tab, the header, and the footer require the `builder:theme` permission. Without it, the designer hides them. Ask your administrator for the permission.

## Brand

Set the logos and the icon that appears in the browser tab:

1. Open the **Theme** tab, then **Brand**.
1. For each field, click **Select** to pick a file from the store's **Assets Library**, or paste a URL.

| Field | Where it shows |
| --- | --- |
| **Logo** | The header in the light theme. |
| **Logo on dark backgrounds** | The footer, and the header in the dark theme. |
| **Favicon** | The icon in the browser tab. |

## Colors

Set the store's colors for the light and the dark theme:

1. Open the **Theme** tab, then **Colors**. The palette shows once the preview has loaded.
1. Select the **Light theme** or the **Dark theme** tab.
1. Open a color family and change its colors. Leave a color empty to keep the Frontend's own.

The Frontend has a dark theme only if you set dark colors. Dark colors apply only together with light ones.

### Generate palettes from brand colors

You can build both palettes from one or two colors. The generated text colors stay readable on their backgrounds.

1. Under **Generate from colors**, enter the **Primary color**. If you need one, also enter the **Second color (optional)**.
1. Click **Generate**. The light and dark palettes are replaced, including the header and footer.
1. To return to the previous palettes, click **Undo** next to **Generate**.

**Contrast (WCAG AA)**, below the colors, lists each text and background pair that falls below WCAG AA, with its ratio and the required ratio. **Publish theme** refuses a pair below WCAG 2.2 AA.

## Fonts and styles

Set the fonts, spacing, and shapes that the whole store uses:

1. Open the **Theme** tab, then **Fonts and styles**.
1. Click **Add font** for each font the theme uses. A theme holds up to four fonts:

    * **Google Fonts**: Type the family as Google Fonts names it, and select its weights. Select only weights the family has. One missing weight stops the whole font from loading, and the fallback font shows.
    * **Own file**: Type a family name, select one weight, and click **Select a font file** to pick a WOFF2, WOFF, TTF, or OTF file from the **Assets Library**. Add the same family again for each other weight or for italic.

    ![Fonts and styles](media/theme-fonts.png){: style="display: block; margin: 0 auto;" }

1. Select the **Text font** and the **Heading font**.
1. Set the other fields you need, for example, heading weight, letter case, corner radii, **Content width**, side space, **Background around the page**, and **Shadow of blocks**. Leave a field empty to keep the Frontend's own value.

    ![Style fields](media/theme-style-fields.png){: style="display: block; margin: 0 auto;" }

1. Click **Save**. The preview shows each change at once. Customers see it after you publish the theme.

!!! note
    * Fields with a length take `px` or `rem`. A number without a unit means `px`.
    * A value outside the field's range is marked under the field and does not reach the preview. **Save** stores nothing until you correct or clear it.
    * Removing a font also clears the fields that use it.

The panel shows the basic fields that people usually set by hand. An AI agent can set more style values, such as other component radii and type scales. The panel keeps the values an agent set, even those it has no field for.

## Menus

A menu is a link list of the store. It has a name, one list per language, and links in order. The header and footer settings select a menu by its name:

| Setting | Where the menu shows |
| --- | --- |
| Header, **Category menu** | The row of links under the search, or the **Catalog** dropdown. On phones, the catalog part of the main menu. |
| Header, **Icons** | The icons next to the search. |
| Footer, a **Menu** block | One column of links. |

To change the links of a menu:

1. In the Back Office, open **Content**, find the store, and open **Link lists**.
1. Open the list in the required language.
1. Change its links and save.

A link list has no draft. A change to its links shows on the Frontend at once, wherever the list is used, without publishing the theme.

## Restyle store with AI agent

An AI agent connected to Site Builder can restyle a store through the same theme parts as the designer: colors, fonts and styles, templates, and menus. The agent's changes are drafts, the same as yours. When an agent publishes the theme, the publication waits for a second person's approval. For more information, see [AI agents](ai-agents.md).

## Publish theme

Theme drafts are shared. When one person saves a header, a color, or a template, everyone sees that draft in the designer preview on every page.

To publish the theme:

1. Save your changes.
1. Click **Publish theme**. The button shows how many drafts are waiting, for example, **Publish theme (3)**.

**Publish theme** puts every theme draft live at once, including drafts other people saved. If a check fails, nothing is published, and the message lists what to fix. **Publish theme** does not publish pages, and a page's **Publish** does not publish the theme.

<br>

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../collaborative-editing">← Collaborative editing</a>
    <a href="../plugin-sections">Plugin sections →</a>
</div>
