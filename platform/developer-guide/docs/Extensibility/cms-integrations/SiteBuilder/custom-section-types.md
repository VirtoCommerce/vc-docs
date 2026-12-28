# Custom Section Types

A custom section type is a section defined in the theme of a store instead of the Frontend code: an HTML template, its CSS, and a settings schema. The Frontend renders it from the published theme, with no build and no release. The designer offers it like any other section, and one type can be placed on any number of pages, each with its own settings.

Usually, an AI agent writes the type through the MCP tools of the Site Builder module. This page describes the format and the rules that every type must meet, so that you can review what an agent produces or write a type yourself. For the steps in the designer, see [Custom sections](/platform/user-guide/latest/site-builder/custom-sections).

A custom section runs no code of its own. Anything that needs logic comes from the Frontend as a [kit tag](#kit-tags) or a [behavior](#behaviors).

## Prerequisites

Before creating a custom section type, make sure you have:

* The **Site Builder** module version 3.1003.0 or higher.
* Frontend version 2.63.0 or higher.
* The **MCP** module version 3.1001.0 or higher, to work through an agent.
* The `builder:theme` permission to create or change a type.
* The `.json-draft` extension in the file extensions whitelist, if the whitelist is used. Theme drafts are saved in such files.

## MCP tools and resources

Before writing a type, open the store once in the designer. Its preview sends the Frontend's catalog of kit tags, behaviors, and palette colors to the Platform. Without the catalog, a type cannot be saved through the tools.

The Site Builder module provides the following tools for custom section types. Each has a dry run that returns errors and warnings and saves nothing:

* `create_section_type` creates a type as a theme draft.
* `change_section_type` changes the name, the settings, the template, or the CSS of a type.

An agent reads the rules and the available building blocks from these MCP resources:

| Resource | Description |
| --- | --- |
| `site-builder://stores/{store_id}/section-kit` | The design rules, the kit tags, the behaviors, the palette, the limits, and an example. |
| `site-builder://stores/{store_id}/section-kit/icons` | The icon names. |
| `site-builder://stores/{store_id}/custom-sections/{type}` | An existing custom section type. |

## File structure

A type is stored in the theme's folder as **custom-sections/{type}.json**. The file name is the type. It starts with `custom-`, contains lowercase letters, digits, and single hyphens, and has at most 64 characters, for example, `custom-stats-band`. Do not rename a type that pages already use.

The file has the following structure:

```json title="custom-stats-band.json"
{
  "format": 1,
  "name": "Stats band",
  "schema": {
    "settings": [
      { "id": "heading", "type": "string", "label": "Heading", "translatable": true, "default": "Why customers choose us" },
      { "id": "background", "type": "color-token", "label": "Background", "default": "color_primary_50" },
      {
        "id": "stats",
        "type": "list",
        "label": "Numbers",
        "element": [
          { "id": "value", "type": "number", "label": "Number" },
          { "id": "suffix", "type": "string", "label": "After the number" },
          { "id": "label", "type": "string", "label": "Label", "translatable": true }
        ]
      }
    ]
  },
  "template": "…",
  "css": "…"
}
```

| Key | Description |
| --- | --- |
| `format` | The format version. The value is `1`. |
| `name` | The name in the **Add section** list. A string, or an object with a string for each language, for example, `en-US`. |
| `schema.settings` | The settings that content managers fill in. |
| `schema.targetTemplates` | Optional. The templates that offer the type. By default, all of them. |
| `schema.limit` | Optional. How many sections of this type can be placed. |
| `schema.icon` | Optional. The icon in the designer. |
| `template` | The HTML template, up to 64 KB. |
| `css` | The CSS, up to 64 KB. |

A theme holds up to 256 custom section types of up to 256 KB in total. To change the size limit, set `SiteBuilder:ThemeSnapshot:CustomSectionsMaxSize` in bytes.

## Settings

The following types of settings are supported:

* `header` and `paragraph`: Text in the settings form. They hold no value.
* `string`: Plain text. With `"format": "url"`, a link.
* `text`: Rich text.
* `number` and `slider`: A number, optionally within `min` and `max`.
* `checkbox`: `true` or `false`.
* `select`: One of `options`.
* `color-token`: A color of the store's palette.
* `images`: One image of the **Assets Library**.
* `calendar`: A date, or a date and time.
* `list` and `object`: Repeated rows, or a group of settings. Their fields are declared in `element`, one level deep.

Set `"translatable": true` for a `string` or a `text` to have a value for each language. An `id` starts with a letter and contains letters, digits, and underscores. The names `id`, `type`, `hidden`, `blocks`, and `__group` are reserved.

If a placed section has no value for a setting, `default` is used. This also applies to a setting added to the type after the section was placed.

## Template

The template is an HTML fragment with one root element. For example:

```html title="template"
<section class="custom-stats-band" data-inview data-inview-once>
  <h2 class="custom-stats-band__heading" data-if="settings.heading">{{ settings.heading }}</h2>
  <ul class="custom-stats-band__list">
    <li class="custom-stats-band__item" data-each="settings.stats">
      <span class="custom-stats-band__value"><span data-count-up="{{ item.value }}">{{ item.value }}</span>{{ item.suffix }}</span>
      <span class="custom-stats-band__label">{{ item.label }}</span>
    </li>
  </ul>
</section>
```

The rules are as follows:

* Use plain HTML elements and kit tags. Scripts, styles, inline SVG, iframes, and form controls are refused.
* Do not use `id`, `style`, or `on*` attributes.
* A class is the type itself or starts with `{type}__` or `{type}-`. The utility classes of the Frontend are not available.
* A link is a path on the site that starts with `/`, an anchor, an `https:`, `mailto:`, or `tel:` address, or a setting with `"format": "url"`.
* An image is a URL of the store's **Assets Library** or an `images` setting.
* Close every element. Markup that the parser has to repair is refused.

### Bindings

Bindings insert settings by path. There are no expressions:

| Binding | Description |
| --- | --- |
| `{{ settings.heading }}` | Inserts the value as text, in the content or in an attribute. For a field of an `object`, use `{{ settings.id.field }}`. |
| `data-each="settings.stats"` | Repeats the element for each row of a `list`. Inside, `item.field` reads the row. Each copy gets the CSS variables `--i`, its index from 0, and `--n`, the number of rows. Not allowed on the root or inside another `data-each`. |
| `data-if="settings.heading"` | Renders the element only if the value is set. With a leading `!`, only if it is not. |
| `data-html="settings.text"` | Inserts a `text` setting as sanitized HTML. The element must be empty. |

### Kit tags

A kit tag renders a component of the Frontend, so it looks and behaves as the rest of the site. It has no content and takes only its own attributes, `data-if`, and `data-each`:

| Tag | Attributes |
| --- | --- |
| `vc-button` | `label`, `to`, `color`, `variant`, `size`, `prepend-icon`, `append-icon`, `full-width` |
| `vc-icon` | `name`, `size`, `color` |
| `vc-badge` | `label`, `color`, `variant`, `size` |
| `vc-products` | `query`, `filter`, `take` (1 to 24), `view` (`grid` or `carousel`), `columns` (1 to 6) |
| `vc-image` | `src`, `alt`, `width`, `height`, `lazy` |
| `vc-link` | `label`, `to` |
| `vc-chip` | `label`, `to`, `icon`, `color`, `variant`, `size`, `rounded` |
| `vc-alert` | `text`, `title`, `color`, `variant`, `size`, `icon`, `with-icon`, `shadow` |
| `vc-typography` | `text`, `tag`, `variant`, `color`, `truncate` |
| `vc-rating` | `value` (0 to 5), `mode`, `size`, `with-text`, `review-count`, `label` |
| `vc-shape` | `icon`, `icon-color`, `bg-color`, `size`, `mask` |
| `vc-property` | `label`, `value` |

### Behaviors

A behavior is switched on by an attribute. It writes attributes, CSS variables, or text, and your CSS does the visual part:

| Attribute | Options | Effect |
| --- | --- | --- |
| `data-inview` | `data-inview-threshold`, `data-inview-once` | Sets `data-visible` while the element is on screen. |
| `data-scroll-progress` | | Sets `--scroll-progress` from 0 to 1 as the element passes through the screen. |
| `data-pointer` | | Sets `--pointer-x`, `--pointer-y`, `--pointer-inline`, and `--pointer-active`. Off on touch screens. |
| `data-count-up` | `data-count-up-duration`, `data-count-up-decimals` | Counts up to the number when the element first shows. |
| `data-countdown` | `data-countdown-part` | Shows the time left until a date in the child elements marked `days`, `hours`, `minutes`, or `seconds`. Sets `data-ended` at the end. A date with a time needs a UTC offset. |
| `data-copy` | | Copies the text on click and sets `data-copied` for 2 seconds. |
| `data-marquee` | | Repeats the content for a seamless loop and sets `--marquee-width` and `--marquee-shift`. |

If the visitor prefers reduced motion, a behavior shows its end state at once.

## CSS

The CSS applies only to the sections of its type. `:scope` is the root element. The CSS of the example:

```css title="css"
:scope {
  padding-block: 2.5rem;
  padding-inline: 1rem;
  background: var(--setting-background);
  color: var(--color-neutral-900);
  font-family: var(--vc-base-font-family, inherit);
}

.custom-stats-band__heading {
  margin-block: 0 1.5rem;
  margin-inline: 0;
  font-family: var(--vc-heading-font-family, inherit);
  font-size: 1.5rem;
  line-height: 1.25;
  text-align: center;
}

.custom-stats-band__list {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 1rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.custom-stats-band__item {
  padding: 1rem;
  border-radius: var(--vc-radius, 0.5rem);
  background: var(--color-additional-50);
  text-align: center;
  overflow-wrap: anywhere;
  opacity: 0;
  transform: translateY(1rem);
}

:scope[data-visible] .custom-stats-band__item {
  animation: custom-stats-band__rise 600ms ease-out calc(var(--i) * 120ms) both;
}

.custom-stats-band__value {
  display: block;
  font-family: var(--vc-heading-font-family, inherit);
  font-size: 2.25rem;
  font-weight: 700;
  line-height: 1.1;
  color: var(--color-primary-700);
}

@container sb-section (min-width: 40rem) {
  :scope { padding-block: 4rem; }
  .custom-stats-band__list { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.5rem; }
}

@container sb-section (min-width: 64rem) {
  .custom-stats-band__heading { font-size: 1.875rem; }
  .custom-stats-band__list { grid-template-columns: repeat(4, minmax(0, 1fr)); }
}

@keyframes custom-stats-band__rise {
  to { opacity: 1; transform: none; }
}

@media (prefers-reduced-motion: reduce) {
  .custom-stats-band__item { opacity: 1; transform: none; }
  :scope[data-visible] .custom-stats-band__item { animation: none; }
}
```

The root element gets a CSS variable for each `color-token`, `images`, `number`, `slider`, and `checkbox` setting. It is named `--setting-{id}`, with underscores written as hyphens.

The rules are as follows:

* Write the layout for the narrow width first, then widen it with `@container sb-section (min-width: …)`.
* Take colors from the palette: `var(--color-{family}-{shade})` or a `color-token` setting. A literal color is saved with a warning, because it ignores the presets and the dark theme.
* Use logical properties, for example, `margin-inline-start` instead of `margin-left`. A physical side is saved with a warning.
* The allowed at-rules are `@media`, `@supports`, `@container`, `@starting-style`, and `@keyframes`. The name of a keyframes rule starts with `{type}__`.
* `position: fixed` and selectors that reach outside the section are refused.
* An image is a URL of the store's **Assets Library** or a `data:image/` URL. Other URLs are refused.

## Accessibility

The following is refused on save:

* An `h1` element. The headings of a section start at `h2`.
* An `img` element without `alt`. Bind `alt` to a setting, or write `alt=""` for a decorative image.
* A link with nothing to read.
* CSS that hides the focus outline.

A skipped heading level, and motion without a `prefers-reduced-motion` rule, are saved with a warning.

## Render budget

The Frontend renders up to 5,000 elements in one section and up to 262,144 characters of setting values. An element with `data-each` counts once per row, the content of `data-marquee` counts twice, and each behavior counts as an element. A section over the budget renders nothing, so keep lists short.

## Validation

A type is checked when it is saved and again when the theme is published. An error names the file and the rule. Nothing is removed from the type silently.

Saving a page does not check that its custom section types exist. If the type is missing from the published theme, the Frontend shows nothing in its place. Publish the theme before the page.

A custom section cannot be placed in the header or the footer.

## Extend section kit

A Frontend module or plugin can add its own kit tags and behaviors for custom sections. The following functions are available starting with Frontend 2.63.0:

* `registerCustomSectionTag(name, tag)` adds a kit tag. The name starts with `vc-`.
* `registerCustomSectionBehavior(name, behavior)` adds a behavior that templates switch on with `data-{name}`.
* `defineBehavior(setup)` creates the directive of a behavior. It passes the value of the attribute and the visitor's motion preference to `setup`.

The names of the built-in tags and behaviors are reserved. If two registrations use the same name, the first one is kept. A registration that breaks a rule is ignored with a warning in the console.

![Readmore](media/readmore.png){: width="25"} [Contract of custom sections in the Site Builder module](https://github.com/VirtoCommerce/vc-module-site-builder/blob/dev/docs/contracts/custom-sections.md)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../contentful-setup">← Contentful setup</a>
    <a href="../../../../Operations/maintenance-tasks-for-sql">Operations. Maintenance tasks for SQL →</a>
</div>
