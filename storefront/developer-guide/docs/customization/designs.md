# Frontend Designs

A design changes the shape of the Frontend: corners, spacing, shadows, fonts, and the look of the header, footer, cards, and widgets. It does not change colors, which come from [presets](visual-theme-customization.md#presets). Any design works with any preset, in light and dark mode.

The Frontend has two designs:

| Design | Look |
| --- | --- |
| `classic` | The default look. |
| `soft` | Rounded buttons and fields, blocks on separate plates, and the Inter and Geologica fonts. The fonts are loaded from Google Fonts. |

The `soft` design has its own styles for the header, footer, menus, home page, catalog, product cards, and sign-in pages. The account, order, cart, and checkout pages get only its general styles, such as corners and fonts.

!!! note
    Designs are available in Frontend version 2.62.0 and higher. This page describes the files of version 2.66.0.

## Select design

The design is set in the Frontend code and applies to all stores that use this build. To change it:

1. Open **client-app/config/settings_data.json**.
1. Set `design`:

    ```json title="client-app/config/settings_data.json"
    "design": "soft"
    ```

1. [Build and deploy the Frontend](../deployment.md).

The name is case-sensitive. If there is no design with this name, the Frontend uses `classic`. Visitors download only the styles of the selected design.

## Customize design

To avoid merge conflicts, do not edit the files in **client-app/designs/soft**. Put your changes in **client-app/assets/styles/_custom.scss**. The selector defines where a rule applies:

```scss title="_custom.scss"
/* Every design */
:root {
  --vc-button-radius: 4px;
}

/* One design */
html[data-design="soft"] {
  --vc-button-radius: 4px;
}

/* One design in dark mode */
html.dark[data-design="soft"] {
  --vc-plate-bg-color: var(--color-neutral-100);
}
```

To replace the fonts of a design, list your font stylesheets in **client-app/designs/custom-fonts.ts**:

```ts title="client-app/designs/custom-fonts.ts"
export const customFonts: Record<string, string[]> = {
  soft: ["https://fonts.example.com/brand-sans.css"],
};
```

Then set the font names in **_custom.scss**, for example with `--vc-base-font-family`.

## Create your own design

Create a design when you need more than a few changes. The example below uses the name `mybrand`:

1. Copy the folder **client-app/designs/soft** to **client-app/designs/mybrand**.
1. In **_tokens.scss** and **index.scss** of the copy, replace `soft` with `mybrand`.
1. Delete the files in **blocks** and **dark** and the lines in **index.scss** that load them. Keep **blocks/vc-widget.scss**.
1. In **design.ts**, replace the font URLs with yours, or leave the list empty.
1. In **_tokens.scss**, replace the values with yours:

    ```scss title="client-app/designs/mybrand/_tokens.scss"
    html[data-design="mybrand"] {
      --vc-radius: 0px;
      --vc-button-radius: 2rem;
      --vc-base-font-family: "Brand Sans", sans-serif;
    }
    ```

1. If no variable covers a change, add a file to **blocks**, name it after the CSS class of the block, and load it in **index.scss**. Dark mode values go to **dark**.
1. Run `yarn check:designs` to check the structure of the design.
1. Set `"design": "mybrand"` in **client-app/config/settings_data.json**.

To preview components in your design, run `yarn storybook:dev` and select the design in the toolbar.

![Readmore](media/readmore.png){: width="25"} [Styles guide in the vc-frontend repository](https://github.com/VirtoCommerce/vc-frontend/blob/2.66.0/client-app/assets/styles/README.md#designs)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../visual-theme-customization">← Visual theme customization</a>
    <a href="../functionality-customization">Functionality customization →</a>
</div>
