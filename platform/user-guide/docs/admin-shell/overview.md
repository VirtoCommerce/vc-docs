# Admin Shell

The **Admin Shell** is a new Vue-based back office for the Virto Commerce Platform, in preview alongside the existing AngularJS back office. It's built on a strangler pattern: a module's screen moves to Vue and takes its slot in a server-built menu. Every screen not yet migrated keeps running inside the shell in an embedded frame, with no break for day-to-day use.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-admin-shell)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-admin-shell/releases)

!!! note
    Admin Shell is a preview release for testing and demos, not yet a replacement for the existing Backoffice.

## Key features

* More than 50 modules have their own Admin Shell screens.
* Coexists with the AngularJS back office. 
* A screen not yet migrated to Admin Shell keeps working inside it through an embedded frame, so switching back offices doesn't hide any feature.
* Automatically switches between right-to-left and left-to-right layout for Arabic, Hebrew, Persian, and Urdu interface languages.
* Shows a notice on every screen when a module fails to start.
* Highlights the menu section of the screen that is open.
* Offers one [search bar with filters and saved views](searching-and-filtering.md) in the lists of many modules.
* Lets administrators [customize the dashboard](dashboard-editor.md) for everyone and for each role.
* Lets administrators [run background jobs](background-jobs.md) and follow their progress.
* Keeps all notifications of a user on the [My notifications](my-notifications.md) page.

## Modules that failed to start

Starting with Admin Shell 3.1101.0, a module that fails to start no longer goes unnoticed. Users with the **platform:module:access** permission see a notice above the screens and the search bar on every screen, classic screens included. The notice gives the number of failed modules and the error of the first one. A failed module takes its screens and API with it, so these features are unavailable until the module is fixed.

![Failed modules notice](media/failed-modules-notice.png){: style="display: block; margin: 0 auto;" }

The notice has three buttons:

* The copy button copies the ID, version, and full error of every failed module. Paste them into a support request.
* **Show failed modules** opens **Modules** > **Failed**.
* **✕** hides the notice until the page reloads. After a reload, in another tab, or after a new sign-in, the notice shows again.

The **Failed** view is the first item under **Modules**. It appears only while a module has failed to start, with a counter. The failures are also counted on the **Modules** menu item and on **Settings** in the main menu, together with available updates.

![Failed modules view](media/failed-modules-view.png){: style="display: block; margin: 0 auto;" }

## Menu highlights open section

The main menu highlights the section of the screen that is open, not the section that was clicked last. This also works for a classic screen opened from a link, for example a link to the classic order list: the menu highlights **Orders**.

![Menu highlights open section](media/menu-highlights-open-section.png){: style="display: block; margin: 0 auto;" }

## Accessible search results

Each result of the **Search or jump to** search (++ctrl+k++) has an accessible name made of its title, description, badge, and details. The **Show all** link states what it shows. Screen reader users can tell the results apart.

## Sign-in types from modules

The **Sign-in type** filter of the [sign-in log](../security/sign-in-log.md) lists the sign-in types of installed modules: passkey, one-time code (OTP), and **Two-step verification (MFA)**. Each type appears only while its module is installed. Sign-in types show translated names in the filter, the column, and the record details.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../platform-overview">← Modules overview</a>
    <a href="../installing-admin-shell">Installing and using Admin Shell →</a>
</div>