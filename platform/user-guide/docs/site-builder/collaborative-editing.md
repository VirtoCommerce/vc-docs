# Collaborative Editing

Two people can work on the same page in the designer at the same time. When both save, Site Builder compares what each of them changed:

* [Changes to different parts merge automatically.](#changes-to-different-parts)
* [Changes to the same part open a merge dialog.](#changes-to-the-same-part)

Nothing is lost without a warning. Before this, the second person to save had to reopen the page and redo the work.

!!! note
    Collaborative editing is available in the **Site Builder** module version 3.1004.0 and higher.

## Changes to different parts

If you and a colleague changed different sections or different page settings, Site Builder merges both sets of changes when you click **Save**. A notice confirms that your changes were merged with the other version and saved.

![Changes merged automatically](media/collab-merged-notice.png){: style="display: block; margin: 0 auto;" }

The designer then reopens the page, so you see the merged result. Until it reopens, the designer is inactive and **Save** is unavailable.

## Changes to the same part

If you and a colleague changed the same section or setting in different ways, the **Someone else saved changes** dialog opens when you click **Save**. Your changes are not saved yet.

![Merge dialog](media/collab-conflict-dialog.png){: style="display: block; margin: 0 auto;" }

The dialog lists:

* Parts changed by both of you. Each part has a **Mine** or **Theirs** choice.
* Parts that only your colleague changed. A merge keeps these changes.

Under each part, a table shows the changed settings with your value and their value. For example, a palette color shows both color codes with a swatch, and a section shows its changed fields. A part shows its first four values, then the number of remaining ones.

To resolve the conflict:

1. For each part changed by both of you, select **Mine** or **Theirs**.
1. Click one of the actions:

    | Action | Result |
    | --- | --- |
    | **Merge** | Saves your changes together with your colleague's, using your choices for the shared parts. |
    | **Save over theirs** | Saves your version and replaces what your colleague saved. |
    | **Load their version** | Discards your unsaved changes and loads what your colleague saved. |
    | **Cancel** | Closes the dialog. Your changes stay unsaved in the designer. |

If your colleague saves again while the dialog is open, Site Builder refuses the merge and shows the dialog again with their latest changes. You only pick a side against a version you have seen.

## Theme files

The same merge works for the parts of the theme: the header, the footer, templates, colors, brand and template rules. Colors, brand and rules merge property by property. For more information about the theme, see [Theme](theme.md).

<br>

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../designer">← Designer</a>
    <a href="../theme">Theme →</a>
</div>
