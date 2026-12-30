---
summary: Learn how to submit and manage reusable software assets to Forge using OutSystems Developer Cloud (ODC).
tags:
  - Best Practices
  - Deploy
  - Forge
  - Libraries
locale: en-us
guid: c611c0a7-9a50-4c1d-9e8c-d51b7a237c3e
app_type: mobile apps, reactive web apps
figma: https://www.figma.com/file/njWXlTZbh2jXc522APrwUf/Forge?type=design&node-id=2902%3A10&t=7VtW3Ksp7qzfotTh-1
platform-version: odc
audience:
  - Developer
  - Platform administrator
outsystems-tools:
  - forge
  - odc portal
coverage-type:
  - apply
isautopublish: true
topic:
  - upload-forge-asset
  - submit-new-forge-version
---

# Submit assets to Forge

Forge is a repository of reusable software assets that help overcome technical challenges and helps to solve business use cases. OutSystems enables you to easily and quickly learn how to build and share an asset in Forge nd scale the number of out-of-the-box solutions in the community. Users who build assets in their organization can submit them seamlessly while being guided to follow the standards required by the Forge.

The following diagram shows the asset submission journey. The journey is slightly different for new assets and updates to existing assets.

![Diagram illustrating the process of submitting new and updated assets to the Forge repository](images/submit-assets-forge-diag.png "Forge Asset Submission Process Diagram")

When you submit a new asset, it gets reviewed by the OutSystems Forge team to make sure it meets the requirements. The asset is added to the Forge Repository, and from ODC Portal, you can see it in Forge and edit the information on the detail page. The asset is only visible to you (the owner) and not to users outside your organization. Once it's approved, all users outside your organization can access your asset. Users see an **Install** button on the asset. If the version is higher than the one a user installed, the user sees an **Update** button.

## Prerequisites

To submit an asset, your asset must meet the following prerequisites:

* Asset names must be unique. The name can't be the same as a name used for a previously submitted Forge asset.
* Submit any dependencies first because you can’t proceed with submission if you’re missing a dependency.
* Assets must have a short description and an icon that you can edit in the original asset.
* Include the [required documentation](document.md) and best practices for your asset.
* Assets must be versioned except for App Templates that are versioned by Forge. Versioning assets is slightly different for apps and libraries.
    * To version libraries, [release them](../libraries/libraries.md#release-library).
    * To version apps, [deploy them](../../deploying-apps/deploy-apps.md) from the Deployment console to production.
* If it is an external library, it must target a [supported .NET version](../external-logic/upgrade-net.md). The same applies to apps with dependencies on external libraries.

## Version numbers and order in Forge

Each version of a Forge asset has a number made of three parts: major, minor, and patch. For example, version `2.1.3` has major number 2, minor number 1, and patch number 3.

Where the version number comes from depends on the type of asset:

* **Library**: You set the version number when you release the library in ODC Portal. Forge uses that number, and you can't change it in the **Submit to Forge** wizard.
* **App**: The **Submit to Forge** wizard suggests a version number. You can change it in the **Change version** pop-up before you submit the app.

Forge orders versions by comparing the major number first, then the minor number, and then the patch number. For example, `2.0.0` is higher than `1.9.9`.

<div class="info" markdown="1">

To update an existing major version of an app, use the same major number. To start another major version, use a major number higher than all the existing ones. For example, if versions `1.4.0` and `2.0.0` of an app are in Forge, submit `1.4.1` to update major version 1, or `3.0.0` to start another major version.

</div>

## Submit an asset to Forge

In ODC Portal, you can submit assets to Forge without needing to upload your assets. When you open Forge, you can browse assets available to install. You can also filter the list to show assets that are, for example, **Installed**, **Pre-installed**, or **Submitted to Forge**.

By default, the asset name, icon, and short description are defined during development. If you want to change them later, you can create a new version with the changes and submit it. The short description displays on the asset's card

1. Log into ODC Portal and open Forge. A list of assets available to install displays.  
1. Click the **Submit to Forge** button. A list of assets developed in your organization displays. Assets that display as disabled don't meet the prerequisites. When you hover over an asset, a tooltip displays and provides guidance about how to enable the asset.

    ![Forge page in ODC Portal with the Submit to Forge button highlighted](images/submit-forge-pl.png "Submit to Forge button in ODC Portal")

1. From this list of assets, select the one you want to submit.
1. Select the asset's revision.

    ![Submit to Forge wizard on the Select an asset revision step, with the table of revisions and their versions highlighted](images/select-asset-revision-pl.png "Select an asset revision in the Submit to Forge wizard")

1. Click **Continue**. The wizard proceeds to **Analyze requirements & dependencies**.
   1. If the asset consumes dependencies that aren't yet submitted to Forge, the wizard indicates the missing assets. For each dependency, Forge validates that the prerequisites are met so the asset can be submitted.
   1. If all the dependencies are already in Forge, or the asset doesn't consume any, you can continue.

   <div class="info" markdown="1" >

   When you are submitting Agentic apps, be aware that you can only submit Agent apps that use trial AI models. If you have a paid model, you need to adapt your app to use an Amazon Nova Pro or Claude Haiku 4.5 trial models before you submit to Forge.

   </div>

1. Optionally, if the asset isn't a library, change the version that the wizard suggests:
    1. Click the pencil icon next to the version. The **Change version** pop-up opens.
    1. Enter the **Major**, **Minor**, and **Patch** numbers for the version to submit.
    1. Click **Save**.

        ![Change version pop-up with the Major, Minor, and Patch fields and the Save button highlighted](images/change-version-pl.png "Change version pop-up in the Submit to Forge wizard")

1. In the wizard, enter a detailed description of your asset. Your description should describe the asset's features and any problem(s) it solves.
1. If the asset is a library, select the library type that the filters will use on the **All assets** page.
1. Add images that best illustrate the asset's features, main use cases, and behavior.
1. Add any limitations that might exist, such as images not resizing correctly in some browsers.
1. Optionally, edit the License.
1. Add the team contact.
1. Add clear and concise documentation to guide developers on how to install and configure the asset and general instructions on how to use it.
1. In the last step, the wizard displays a preview of the assets detail page for you to review.
1. Click **Submit** to finalize the process.

    <div class="info" markdown="1">

    To check assets you've submitted to Forge, in the **Filters** panel select **My assets** > **Submitted to Forge**.

    </div>

## Submit a new version to Forge

When an asset gets updated, resubmit it to Forge to share the changes. The updated asset must have the same name as the original asset.

Follow these steps to submit a new version of your asset:

1. From the top right, click the **Submit to Forge** button. A list of assets developed in your organization displays.
1. From this list of assets, select the asset with the new version that you want to submit.
1. Select the asset's revision.
1. Click **Continue**. The wizard proceeds to **Analyze requirements & dependencies**.
   1. If the asset consumes dependencies that aren't yet submitted to Forge, the wizard indicates the missing assets. For each dependency, Forge validates that the prerequisites are met so the asset can be submitted.
   1. If all the dependencies are already in Forge, or the asset doesn't consume any, you can continue.
   1. If the asset consumes dependencies that aren't yet submitted to Forge, a pop-up displays indicating the missing assets. For each dependency, Forge validates that the prerequisites are met so the asset can be submitted.
1. Optionally, if the asset isn't a library, change the version that the wizard suggests:
    1. Click the pencil icon next to the version. The **Change version** pop-up opens.
    1. Enter the **Major**, **Minor**, and **Patch** numbers. The new version must be greater than the version that the pop-up shows.
    1. Click **Save**.
1. In the wizard, enter a detailed description of your asset. Your description should describe the asset's features and any problem(s) it solves.
1. If the asset is a library, select the library type that the filters will use on the **All assets** page.
1. Review the images that best illustrate the asset's features, main use cases, and behavior.
1. Verify the release notes have information that describes the changes made to the asset.
1. Review the License if changes were made.
1. Optionally, add or edit the team contact.
1. Verify the documentation of the asset and update it if necessary.
1. In the last step, the wizard displays a preview of the assets detail page for you to review.
1. Click **Submit** to finalize the process.

## Submit a version on an older major version

To fix an older major version after a newer major version is live, submit a patch or minor version on the older one. Use the procedure to submit a new version to Forge. In the **Change version** pop-up, enter the major number of the version that you want to update. The pop-up then shows the requirement that the version number must meet for that major version.

You can't submit a library version on an older major version. A library gets its version number when you release it in ODC Portal, not in the **Submit to Forge** wizard. **Release library** only accepts a version number that's higher than the library's highest version. For example, after you release versions `1.4.0` and `2.0.0` of a library, the next release must be higher than `2.0.0`. You can't release `1.4.1`.
