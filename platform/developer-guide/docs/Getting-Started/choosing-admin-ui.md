# Choosing the Admin UI

Starting with Platform 3.1092.0, the Platform is API only. The back office is delivered by admin UI modules that you install like any other module. Without one, the Platform runs and serves its APIs, but there is no sign-in page and no back office.

This page explains what to do when you upgrade, how to choose which back office opens at the site root, how to run a node without a UI, and how to add your own admin UI.

## Admin UI modules

Virto Commerce provides two admin UI modules. You can install either one or both.

| Module | App ID | Priority | Back office |
| --- | --- | --- | --- |
| [VirtoCommerce.AdminAngularJs](https://github.com/VirtoCommerce/vc-module-admin-angular-js/releases) | `platform` | 100 | The classic AngularJS back office. Before Platform 3.1092.0, it was part of the Platform. |
| [VirtoCommerce.AdminShell](https://github.com/VirtoCommerce/vc-module-admin-shell/releases) | `admin-shell` | 50 | [Admin Shell](/platform/user-guide/latest/admin-shell/overview), the Vue-based back office, in preview. |

Version 3.1092.0 of each module is the first one that works with this model. It requires Platform 3.1092.0 or higher. Later versions require later Platform versions, so check `platformVersion` in the **module.manifest** file of the version you install.

## Upgrade to Platform 3.1092.0 or higher

!!! warning
    Add the Admin AngularJS module in the same deployment as the new Platform version. An upgrade does not install it for you, and without it users cannot open the back office.

The **commerce** module group includes both admin UI modules, but it is applied only to new installations:

* `vc-build update` changes the versions of the modules that are already listed in **vc-package.json**. It does not add the admin UI modules.
* The installation wizard installs the group only when the Platform has no modules. The wizard itself is a part of the AngularJS back office.

To upgrade an existing installation:

1. Update the Platform and the modules:

    ```console
    vc-build update -edge
    ```

1. Add the Admin AngularJS module to **vc-package.json** and install it:

    ```console
    vc-build install -module VirtoCommerce.AdminAngularJs
    ```

    This command installs the latest version of the module, which may require a later Platform version than yours. To install a specific version, add it after a colon, for example, `-module VirtoCommerce.AdminAngularJs:3.1092.0`.

    If you maintain **vc-package.json** by hand, add the module to the `Modules` list of the `GithubReleases` source:

    ```json title="vc-package.json"
    {
      "Id": "VirtoCommerce.AdminAngularJs",
      "Version": "3.1092.0"
    }
    ```

    Use a version that supports your Platform version.

1. If you upgrade from a Platform version earlier than 3.1050.0, also add the [Background Jobs module](https://github.com/VirtoCommerce/vc-module-background-jobs/releases) in the same way. Since that version, background jobs are a separate module.
1. Deploy the Platform and the modules together, and restart the Platform.
1. Open the site root and check that the sign-in page appears.

The back office works as before the upgrade: the module contains the same screens, serves its files from the same URLs, and loads the AngularJS screens of other modules.

!!! note
    Do not only copy the module to the **modules** folder if you manage the installation with vc-build. `vc-build install` removes modules that are not listed in **vc-package.json**.

### Restore a missing back office

If no admin UI module is installed, the site root shows the following text instead of the sign-in page:

```text
The platform is running. No admin UI is installed on this instance.
To use the back office, install an admin UI module.
```

The REST API, sign-in endpoints, and **/health** keep working. The **Modules** screen is not available because it belongs to the back office. Install the module with vc-build as described above, then restart the Platform.

## Choose what opens at the site root

One admin UI opens at the site root (`/`). Every installed admin UI is also available at `/apps/{appId}/`.

By default, the installed admin UI with the highest priority opens at the root. To choose another one, set `VirtoCommerce:PlatformUI:RootApp` to its app ID and restart the Platform:

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "PlatformUI": {
      "RootApp": "admin-shell"
    }
  }
}
```

You can also use the `VirtoCommerce__PlatformUI__RootApp=admin-shell` environment variable.

| Installed modules | RootApp | Site root | Other addresses |
| --- | --- | --- | --- |
| None | Any | Notice that no admin UI is installed. | None |
| Admin AngularJS | Empty | AngularJS back office. | The same back office at `/apps/platform/`. |
| Admin Shell | Empty | Admin Shell. AngularJS screens are not available in it. | Admin Shell at `/apps/admin-shell/`. |
| Both | Empty | AngularJS back office. | Admin Shell at `/apps/admin-shell/`. |
| Both | `admin-shell` | Admin Shell. | AngularJS back office at `/apps/platform/`. |
| Any | `none` | Notice that no admin UI is served at the site root. | Installed admin UIs at `/apps/{appId}/`. |

If `RootApp` contains an ID that no installed module declares, the Platform writes a warning to the log and uses the admin UI with the highest priority.

!!! note
    Admin Shell shows AngularJS screens in a same-origin frame. When you use both back offices, set `SecurityHeaders:FrameOptions` to `SameOrigin` and `SecurityHeaders:FrameAncestors` to `Self`. See [SecurityHeaders](../Configuration-Reference/appsettingsjson.md#securityheaders).

### Reverse proxy rules

Under `/apps/platform/`, the Platform answers as at the site root. For example, `/apps/platform/api/...` is handled as `/api/...`, with the same authorization. If your reverse proxy or WAF allows or blocks paths by prefix, extend the rules to the `/apps/platform/` form.

## Run a node without a UI

An instance that serves only a Frontend or integrations does not need a back office. Choose one of the following options:

| Option | Result |
| --- | --- |
| Do not install admin UI modules. | There is no admin UI on any address. |
| Set `RootApp` to `none`. | The site root shows a notice. Installed admin UIs still open at `/apps/{appId}/`. |
| Set `VirtoCommerce:PlatformUI:Enable` to `false`. | Admin UIs are turned off, whatever `RootApp` contains. |

The REST API and **/health** work in all three cases.

The effect of `Enable: false` depends on the Platform version:

* Before Platform 3.1115.0, the site root shows a notice and the AngularJS back office refuses to open. Admin Shell still opens at `/apps/admin-shell/`.
* In Platform 3.1115.0 and higher, the root address of every admin UI, for example `/apps/admin-shell/`, shows the same notice with the `200` status. The files of admin UIs, and the files that modules add to them, return `404`. Apps that are not admin UIs keep working.

When `Enable` is `false`, `GET /api/platform/common/ui/context` returns `404`.

## Add your own admin UI

Any module can provide an admin UI. To add one:

1. Create a module with a web app. See [Register an app in the module manifest](../custom-apps-development/how-to-register-new-app.md).
1. Add the `<adminUI>` element to the app in **module.manifest**:

    ```xml title="module.manifest"
    <apps>
      <app id="my-admin">
        <title>My Admin</title>
        <placement>AppMenu</placement>
        <adminUI priority="150" hosting="App" />
      </app>
    </apps>
    ```

1. Read the values that the UI needs before sign-in from `GET /api/platform/common/ui/context`. This anonymous endpoint returns the Platform version, the environment banner, and the installed admin UIs with their URLs.
1. Sign users in with the OAuth endpoint of the Platform, `/connect/token`.
1. To load UI plugins from other modules, request `GET /api/apps/{appId}/manifest`. See [Back-office UI modularity](../Fundamentals/Modularity/07-backoffice-app-modularity.md).

The `<adminUI>` element has the following attributes:

| Attribute | Description |
| --- | --- |
| `priority` | When `RootApp` is empty, the admin UI with the highest priority opens at the site root. |
| `hosting="App"` | Default. A static single-page app from the **Content/{appId}** folder of the module, or from the folder set in `<contentPath>`. Its page must load files by absolute URLs, such as `/apps/my-admin/...`, and use the URL hash for routing. |
| `hosting="Endpoint"` | The module renders the page itself. It maps an action to `/`, marks it with `[AdminUIPage("my-admin")]`, and answers GET and HEAD requests. |

A page with `hosting="Endpoint"` is also served at `/apps/{appId}/`. For its relative URLs to work there, build `<base href>` from the request path base, `AdminUIRequestFeature.MountPath`, and a trailing slash.

An app without `<adminUI>` can also open at the site root if you set `RootApp` to its ID. The Platform then treats it as `hosting="App"`.

To control which accounts can enter the back office, see [Restrict admin UI access](../Fundamentals/Security/authorization/restrict-admin-ui-access.md).

![Readmore](media/readmore.png){: width="25"} [PlatformUI settings reference](../Configuration-Reference/appsettingsjson.md#platformui)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../production-and-development-modes">← Production and Development modes</a>
    <a href="../Installation-Guide/windows">Installation on Windows →</a>
</div>
