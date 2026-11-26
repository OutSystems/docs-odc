---
summary: OutSystems Developer Cloud (ODC) merge in ODC Studio helps you compare app revisions side by side and resolve conflicting textual and visual changes.
locale: en-us
guid: ac454655-5a7f-47fb-8797-584d44f89894
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/file/6G4tyYswfWPn5uJPDlBpvp/Building-apps?type=design&node-id=4002%3A173&mode=design&t=upO9mxr7in19rYkC-1
tags:
  - 1-Click Publish
  - Deploy
  - Development lifecycle
  - Troubleshooting
  - UI
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
coverage-type:
  - apply
  - unblock
content-type:
  - conceptual
  - procedure
isautopublish: true
---

# Merge the work

When many developers work on the same app, you often need to incorporate other people's changes. If there are no conflicts, ODC Studio automatically integrates the differences. If ODC Studio detects conflicts, it prompts you to resolve them manually. To publish the app, update your local revision, resolve all conflicts, and then publish it.

The merge capabilities are designed with the OutSystems visual language in mind, letting you review changes for both visual and textual elements.

![Screenshot showing the conflicts detected during the merge process in ODC Studio](images/conflicts-detected-odcs.png "Conflicts Detected in ODC Studio")

What follows is an overview of the merge feature. For step-by-step instructions on conflict resolution, refer to [Compare and merge example](merge-example.md). For more information about merge operations in OutSystems, refer to [The merge feature and team collaboration](concepts.md).

## Conflicting revision found

The **Conflicting revision found** window appears when the published revision of the app has changes that conflict with your local revision. When the revisions have no conflicting changes, the window title is **Override revisions**. The window has the following buttons:

**Override with this revision**
:   Publishes your local revision and replaces the published revision. ODC Studio asks you to confirm before it discards all changes in the published revision. The button doesn't appear after you undo a merge.

**Compare revisions**
:   Opens the **Compare and Merge** window. Preview the changes between both revisions and edit the local revision before publishing.

**Cancel**
:   Closes the window without publishing or merging.

![Screenshot of the 'Conflicting revision found' window in ODC Studio](images/modified-version-detected-odcs.png "Conflicting Revision Found in ODC Studio")

## Compare and merge window

Open the **Compare and Merge** window by clicking **Compare revisions** in the **Conflicting revision found** window. The window shows the local and published revisions side by side. You select and incorporate both textual and visual elements. Conflicting elements are labeled **Conflict (Modified)** or **Conflict (Deleted)**. Double-click an element to open its details screen.

## Edit the textual elements

During a merge, you edit textual elements such as CSS, JavaScript, and property values inside elements that are in conflict. Examples include SQL expressions, descriptions, and text in widgets. Textual elements that aren't in conflict are read-only. To open a textual element, double-click it.

An element in conflict opens in two tabs that show its different revisions and origins.

The **Merged revision (# of conflicts)** tab shows the editable text and the comparison:

* **Merged revision** pane: The textual element saved locally during a merge. It contains **both** the automatically merged text and the conflicting changes you need to resolve. You edit this text.
* **The other revision** pane: The textual element in the published revision of the app. You can't edit this text.

The **Your revision** tab shows a read-only comparison:

* **Your revision** pane: The textual element in the local revision of the app. You can't edit this text.
* **The other revision** pane: The textual element in the published revision of the app. You can't edit this text.

An element that isn't in conflict opens only the **Your revision** tab, and both panes are read-only.

### Resolve conflicts in the textual elements

In the **Merged revision (# of conflicts)** tab, do the following to select the changes you keep in the local revision:

* To accept the changes from the published revision, click the arrow in **The other revision** pane.
* To accept the changes from the local revision, select the check box in **Merged revision** pane.
* To change the resulting local revision, edit the text in **Merged revision** pane.

![Screenshot of the 'Compare and Merge' window showing how to resolve textual conflicts in ODC Studio](images/conflicts-text-odcs.png "Resolving Textual Conflicts in ODC Studio")

### Highlight all differences

When an element has conflicts to resolve, the **Merged revision** pane highlights only the lines with conflicts. To highlight all changes, select the **Highlight all differences** check box on the **Merged revision (# of conflicts)** tab. When no conflicts remain to resolve, ODC Studio selects the check box by default.

### Color reference

The highlights in different colors help identify the differences between the revisions. To see a tooltip description, hover over the highlight.

Here are the color descriptions.

| Color | Name | Meaning |
| --- | --- | --- |
| ![Color reference indicating a gray highlight for a deleted line in the merge comparison](images/color-modifed-deleted-odcs.png "Color Reference for Deleted Line") | Gray | Deleted line |
| ![Color reference indicating a green highlight for an inserted line in the merge comparison](images/color-modifed-added-odcs.png "Color Reference for Inserted Line") | Green | Inserted line |
| ![Color reference indicating a light blue highlight for a modified line without conflicts in the merge comparison](images/color-modifed-light-odcs.png "Color Reference for Modified Line Without Conflicts") | Light blue | Modified line with no conflicts, no changes in this revision |
| ![Color reference indicating a red highlight for a line with conflicts in the merge comparison](images/color-modifed-conflict-odcs.png "Color Reference for Line With Conflicts") | Red | Modified in both revisions, has conflicts |

### Finalize the merge

After you select which changes to accept, the **Compare and Merge** window offers the following actions. The actions that appear depend on how you started the merge.

* **Merge and publish**: Merges the selected changes into the local revision and publishes the app. This action appears when you start the merge by publishing with **1-Click Publish**.
* **Merge**: Merges the selected changes into the local revision so you can continue working. To publish later, use **1-Click Publish**.
* **Cancel**: Opens a confirmation dialog that asks "Do you want to cancel merge?" Click **Cancel merge** to exit, or **Keep comparing** to return to the **Compare and Merge** window.

In a read-only comparison, the window shows **Close** instead of **Cancel** and doesn't show **Merge**.

## Recover previous merge

ODC Studio saves merge selections and changes automatically. The **Recover Previous Merge** dialog appears when you start a merge and ODC Studio finds selections from an earlier merge that didn't finish. For example, you cancelled the merge with **Cancel merge**, or ODC Studio closed unexpectedly during the merge.

The dialog asks "Do you want to restore the selections and changes from the previous merge?"

* Click **Yes** to resume from where you left off without losing the previous edits.
* Click **No** to discard the saved merge edits and start fresh.

![Screenshot of the 'Recover Previous Merge' dialog in OutSystems Developer Cloud Studio](images/recover-previous-merge-dialog-odcs.png "Recover Previous Merge Dialog in ODC Studio")
