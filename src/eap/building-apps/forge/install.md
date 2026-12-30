---
summary: "Install Forge assets in OutSystems Developer Cloud (ODC) from ODC Portal or OutSystems MCP, update them, or clone them to customize them."
tags:
  - Agentic
  - Forge
  - Lifecycle
helpids: 30477
locale: en-us
guid: 515576a8-5acd-449b-af7c-d2c0670056dd
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/design/njWXlTZbh2jXc522APrwUf/Forge?node-id=4515-100
audience:
  - Developer
  - Front-end developer
  - Platform administrator
outsystems-tools:
  - forge
  - odc studio
coverage-type:
  - remember
  - apply
topic:
  - clone-forge-asset
  - install-forge-component
  - update-forge-asset
isautopublish: true
---

# Install or update a Forge asset

Forge assets become available only after they go through a submission and approval process. Once an asset is in Forge, users can install it in their organization. The asset is then accessible in ODC Studio. The label displays additional information on the details page. A Forge asset can have any of the following labels.

<div class="info" markdown="1">

In a multi-portfolio organization, Forge installation and updates are portfolio-scoped. For more information, refer to [Forge assets with multiple portfolios](../../manage-platform-app-lifecycle/portfolios/portfolios-forge.md).

</div>

| Label / button | Description |
| :-------------- | :----------------------------------------------------------------------------------------- |
| Install | The asset is ready to install |
| Installing | The asset is installing |
| Installed | The asset is installed and is ready to use |
| Update | The asset has a higher version than the one installed in your organization’s environment |
| Updating | The asset is updating |

Following the procedures to Install and Update a Forge asset.

<div class="info" markdown="1">

If you are installing an Agentic app, you must have the AI Trial Model used in the app added to your tenant. To do this:

1. Go to AI Models on ODC Portal.
1. Click on **Add AI Model**.
1. Add the available trial models on the Trial Models tab.

</div>

## Install a Forge asset

Your organization's sharing rules govern the install. The install dialog lists the sharing rules the install creates for the asset's dependencies. If you have the **Share elements** permission, the install creates the listed rules. If you don't, the install is blocked only when it needs a rule for a dependency that isn't shared with the installed asset, and the message names the library. In that case, ask someone who holds the **Share elements** permission over that library. An install that needs no rule works for everyone. For more information, refer to [Forge installs](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules-and-publishing.md#forge-installs).

Follow these steps to install an asset:

1. Open Forge to display the assets. If you don’t see your asset, you can use Search.

    ![Forge page in ODC Portal with asset cards that show the Install, Update, and Installed buttons](images/forge-assets-pl.png "Asset cards in Forge")

1. Do one of the following:

    * From the Forge assets card, click **Install**.
    * From the Forge assets card, click anywhere. The Details page opens for you to learn more about the asset. When ready, click **Install**.

    <div class="info" markdown="1">

    A progress spinner displays in the **Install** button. A panel also displays in the bottom-right corner of the screen and shows all the assets and direct dependencies being installed and the installation status of each. When the installation successfully completes, an **Installed** label displays on the card and in the panel. If an installation fails, the **Failed** label displays in the panel. For more information, you can click on the label to display the error.

    </div>

1. To use the asset, open it in ODC Studio.

## Install an updated Forge asset

An asset owner can release additional versions of an asset that you already installed. When the asset has a higher version than the one you installed, the **Update** button displays on the asset card. When you click **Update**, Forge installs the highest version.

To install a different version, use the button next to that version in the **Versions** tab on the Details page. You can't install a version that's lower than the one you installed.

The version released last isn't always the highest version. An owner can also release a patch on an older major version. If you installed an older major version, **Update** installs the highest version, which is on a newer major version.

Follow these steps to update an installed asset.

1. Open Forge to display the assets. If you don’t see your asset, you can use Search.
1. Do one of the following:

    * To install the highest version, click **Update** on the Forge assets card.
    * To install a different version, click anywhere on the Forge assets card. The Details page opens. Open the **Versions** tab, and click **Install** or **Update** on the version to install.

        ![Versions tab of the KeyStore Plugin asset, sorted by version number, with Update buttons on the versions higher than the installed version 1.4.1](images/key-store-plugin-pl.png "Versions tab of a Forge asset")

    <div class="info" markdown="1">

    A progress spinner displays in the button. A panel also displays in the bottom-right corner of the screen and shows all the assets and direct dependencies being installed and the installation status of each. When the installation successfully completes, an **Installed** label displays on the card and in the panel. If an installation fails, the **Failed** label displays in the panel. For more information, click the label to display the error.

    </div>

1. To use the asset, open it in ODC Studio.

Sharing rules govern an update in the same way as an install. For more information, refer to [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).

## Install or update a Forge asset with OutSystems MCP {#install-outsystems-mcp}

An MCP host is the AI application you connect to OutSystems MCP, such as Claude Code or Cursor. From an MCP host, you can ask the agent to find, install, or update a Forge asset. The agent installs the asset and its Forge dependencies in your organization's [main portfolio](../../manage-platform-app-lifecycle/portfolios/portfolios-overview.md) unless you name another portfolio in your request. In an organization with multiple portfolios, the install or update fails when the asset is already installed in a portfolio other than the target portfolio. To update an asset that's installed in another portfolio, ask the agent to use that portfolio.

To install through OutSystems MCP, you need the **Forge** > **Install/Update assets** permission on the target portfolio. Before an install, the tool description instructs the agent to confirm the asset, the version, and the target portfolio with you.

For more information, refer to [Platform services](../../agentic-development/outsystems-mcp/tool-reference.md#platform-services).

## Modify an installed Forge asset

Although Forge provides reusable assets to help you build your apps, you might want to make changes to an asset. For example, you might want to modify an asset to change a connector that better meets your organization's needs.

When you install a Forge asset from the ODC Portal, the asset is automatically locked. You can’t edit Forge assets, but you can make changes by cloning the original asset. Your original Forge asset continues to be available in your tenant. If you have references to the original Forge asset, You might want to consider updating the  references to your cloned asset.

<div class="info" markdown="1">

Remember, cloned assets aren't supported. You lose the benefit of being able to easily take advantage of updates once you create your clone.

</div>

When you attempt to open a Forge asset in ODC Studio, a prompt displays asking if you want to create a clone. The clone is a duplicate of the original asset, but it’s no longer related to the original asset. OutSystems recommends using a naming convention that includes the word **clone** and a number such as **clone_#_of_name_of _asset**. When you first publish a clone, ODC Studio creates the sharing rules that let it use the assets it references, if you hold the **Share elements** permission over them. Once you publish your app, you can reference it as well. For more information, refer to [Clones and templates when producers aren't shared](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules-and-publishing.md#clones-templates).

If a new version of the original asset becomes available and has functionality you want to use and modify, you must copy it to your clone. To identify the differences between clone_1 (your original clone) and the updated Forge asset, you can use OutSystems **Compare and merge with another version** function. To use this function, you must create a clone of the updated asset. Then you can compare clone_1 to clone_2. The result shows where the differences exist. Then, you can make the changes to clone_1.

Sometimes, documentation for a Forge asset includes the contact information for the owner. If the Forge asset owner is listed, you can contact them and discuss the updates you want to make.
