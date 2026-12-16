---
summary: ODC screen blocks reuse across apps by creating a shareable block in a library and adding it to mobile or web apps in ODC Studio.
tags:
  - Blocks
  - Libraries
  - OutSystems UI
  - UI
locale: en-us
guid: a62501dc-9ec8-41f6-add8-50b3e3934b8b
app_type: mobile apps, reactive web apps
figma: https://www.figma.com/file/6G4tyYswfWPn5uJPDlBpvp/Building-apps?type=design&node-id=3203%3A8810&t=ZwHw8hXeFhwYsO5V-1
platform-version: odc
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
coverage-type:
  - apply
topic:
  - blocks-across-apps-odc
  - reuse-ui
isautopublish: true
---

# Create and Reuse Screen Blocks

<div class="info" markdown="1">

Applies to the OutSystems UI framework only.

</div>

With Blocks, you can have part of the UI in one place, so changes to the Blocks are automatically visible in all Screens that use it.

Here are notes about reusing Block across **different apps**:

* Reusable blocks can only be created by libraries.
* Blocks must be shareable, and a sharing rule must let the consuming app use the library that holds them.
* You can reuse Blocks in Web Apps and Mobile Apps.

## Using Blocks

Here is an example, with two sample apps, of how you can reuse a Block from library in a Mobile App.

**Create a shareable Block in a library:**

1. Create a new library.
1. In the library, go to **Interface** > **UI Flows** > right-click **Add UI Flow** > select **Add Block**. Name the Block **MyBlock**.
1. Set the **Shareable** property of Block to **Yes**.
1. Add some content to the Block. In our example we dragged a Text Widget and entered sample text "Hello from My Reactive App!".

    ![Screenshot of the source Web App with a public Block named MyBlock containing the text 'Hello from My Reactive App!'](images/block-reuse-app-odcs.png "Source App with Public Block")

1. Publish and [release the library](../../libraries/libraries.md#release-a-new-version-of-a-library-release-library).

**Reuse the Block in MyPhoneApp:**

1. Create a new Mobile App.
1. Add a Screen to the app.
1. Open **Add shared elements** (CTRL+Q) and search for our library. Select the library.
1. In left pane navigate to **UI Flows** > **Main Flow** > select **MyBlock**. Click **Apply** to confirm and close.

    ![Dialog window showing the Manage Dependencies interface with MyBlock selected from the MyReactiveApp for reuse in a Mobile App](images/block-reuse-app-public-elements.png "Block in Manage Dependencies Dialog")

1. In the Mobile App, navigate to **Interface** > **MyReactiveApp** (name of our example library) > **MainFlow2** > **MyBlock**.
1. Drag MyBlock to the Screen. You should see "Hello from My Reactive App!" in the preview.

    ![Preview of the Mobile App interface showing the reused MyBlock with the text 'Hello from My Reactive App!' on the screen](images/block-reuse-target-app.png "Source Block in Target App Preview")

1. Publish the app.

In **Add shared elements**, ODC Studio offers only the elements the asset is allowed to use, so the library appears only when it's shared with the app. If the library isn't listed, refer to [Troubleshoot sharing rules](../../../manage-platform-app-lifecycle/sharing-rules/troubleshoot-sharing-rules.md). For more information, refer to [Control element reuse with sharing rules](../../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).
