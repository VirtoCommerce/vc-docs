# Staying on Page Builder

You can keep [Page Builder](../page-builder/overview.md) for a while, so that platform and Frontend updates do not move you to Site Builder by accident.

## What Page Builder gets

Page Builder is in maintenance. It gets bug fixes and security fixes only. New features go into [Site Builder](overview.md). The date Page Builder support ends will be announced separately. Plan the move with [Switching from Page Builder](switch-from-page-builder.md).

## Who stays on Page Builder

Staying on Page Builder fits:

* A store whose Frontend is older than version 2.64.0, or a fork not yet merged with it. The Site Builder designer says such a Frontend does not support it.
* A store whose Frontend is not built on vc-frontend.
* A team that needs time to update its Frontend or plan the move.

## What to do

To stay on Page Builder, follow the three steps below.

### Step 1. Keep the Page Builder module up to date

Keep the module and its fixes:

* Keep **Page Builder** installed, and do not install **Site Builder**. Installing Site Builder means uninstalling Page Builder.
* Before you apply module updates, check the list for Site Builder. A module bundle or a deployment script that lists Site Builder replaces Page Builder.
* Update to the latest Page Builder release your platform version supports. The latest release needs platform version 3.1095.0 or higher. Older platforms get fixes on the Page Builder support lines `support/3.1032` and `support/3.1012`.

### Step 2. Keep the Frontend on Page Builder when you update it

Frontend version 2.64.0 and higher turns `site_builder_enabled` on by default. A store that stays on Page Builder turns it off:

```json title="client-app/config/settings_data.json"
"site_builder_enabled": false
```

With it off, the Frontend works with Page Builder. The Page Builder designer shows it in its preview, and pages take their heading and breadcrumbs from the page settings.

In a fork, keep `false` in the fork's own **settings_data.json** when you merge upstream vc-frontend 2.64.0 or higher.

### Step 3. Check roles after updating to Page Builder 3.1041.0

Page Builder 3.1041.0, and the fixes 3.1032.5 and 3.1012.4, tighten what each permission allows:

* Publishing a page needs `builder:publish`, and reading pages needs `builder:read`.
* A page whose content is not a valid page document cannot be saved.
* Among the theme files in **config/**, the designer can write only **config/settings_data.json**.
* Theme templates cannot be published from the designer. The Frontend reads its bundled product template, as it has since version 2.10.0.

Give `builder:publish` to editors who publish, and check that every editor still has `builder:read`.

## When you are ready to move

To move to Site Builder:

1. Update the Frontend to version 2.64.0 or higher, or merge it into your fork, and set `site_builder_enabled` to `true`.
1. Follow [Switching from Page Builder](switch-from-page-builder.md): replace the module, open the designer once, and move page headings and breadcrumbs to sections with the **Move page settings** tool.

[What carries over](switch-from-page-builder.md#what-carries-over) lists what you keep. Back up the database and the content storage first.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../switch-from-page-builder">← Switching from Page Builder</a>
    <a href="../designer">Designer →</a>
</div>
