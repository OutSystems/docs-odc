---
summary: ODC merge feature. How automatic revision merging, conflict resolution, and comparing revisions work in OutSystems Developer Cloud (ODC) Studio.
tags:
  - Deploy
  - Development lifecycle
  - Troubleshooting
locale: en-us
guid: c9965707-75fb-442f-ad27-6fbe322fcf08
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/file/6G4tyYswfWPn5uJPDlBpvp/Building-apps?type=design&node-id=4002%3A219&mode=design&t=upO9mxr7in19rYkC-1
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
coverage-type:
  - apply
  - understand
content-type:
  - conceptual
isautopublish: true
---

# The merge feature and team collaboration

OutSystems Developer Cloud (ODC) assigns each published app an incremental revision number. You restore an app to, or compare an app with, any previous revision on the server.

Multiple developers can work on the same app at once. When you publish, ODC merges your changes with other developers' changes. If conflicts remain, ODC Studio shows **Conflicting revision found**.

For more information about the merge feature, refer to [Merge the work](intro.md).

## Automatic merge of app revisions

ODC performs an automatic merge when no visual or textual elements conflict. Visual elements include screens and widgets. Textual elements include CSS and JavaScript. For example:<br/>

1. Other developers open revision 4 of the app and start developing it.
1. You also open revision 4 of the app and begin developing.
1. The other developers publish their changes.
1. You publish your changes, and ODC detects changes to be merged based on the revision from which both developers started developing (V4).
1. ODC automatically merges the changes, and then you can publish the app.

![Flowchart illustrating the automatic merge process of app revisions in OutSystems Developer Cloud](images/automatic-merge-app-versions-diag.png "Automatic Merge of App Revisions Diagram")

## Resolve merge conflicts

When multiple developers modify the same app elements, ODC can't automatically merge the work. You must resolve the conflicts manually by choosing the changes you want to publish. For example:<br/>

1. Other developers open revision 4 of the app in ODC Studio and start developing it.
1. You open revision 4 of the app in ODC Studio and start developing.
1. The other developers publish their changes.
1. You publish your changes.
1. ODC detects changes to be merged based on the revision from which both parties started developing (V4). The **Conflicting revision found** window displays the following options:
    * **Override with this revision**: Replaces the published changes with your changes.
    * **Compare revisions**: Compares published changes and your changes to select which change to publish.
    * **Cancel**: Closes the window without publishing or merging.
1. Select **Compare revisions** to display a compare and merge screen between the published and your changes.
1. Select the changes you want to keep and select **Merge and publish**.

![Diagram showing the steps to resolve merge conflicts in OutSystems Developer Cloud](images/resolve-merge-conflicts-diag.png "Resolve Merge Conflicts Diagram")

## Compare and merge revisions

You compare the changes of your local app with a previously published revision of the app on the server. From the top left corner in ODC Studio, select the menu icon > **App** to display a list of options:

* **Compare and Merge with published revision**: Compares the published revision of the app with the currently open app.
* **Compare and Merge with another revision of file**: Fetches the list of available revisions from the server. Select one revision to compare with the currently open revision. You can also load a local app from your system.
