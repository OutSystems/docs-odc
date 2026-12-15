---
summary: OutSystems Developer Cloud (ODC) hotfix deployment lets you fix production apps in ODC Studio, validate changes, and merge fixes to development.
tags:
  - 1-Click Publish
  - Deploy
  - Development lifecycle
  - Lifecycle
  - Quality Assurance
  - Testing
  - Troubleshooting
topic:
  - hotfix-in-qa
  - deploy-hotfix-production
guid: 91d8911f-25f0-4773-96cf-1558db0077c1
locale: en-us
app_type: mobile apps,reactive web apps
platform-version: odc
figma: https://www.figma.com/design/B7ap11pZif6ZobXV6HC1xJ/Deploy-your-apps?node-id=3515-130&p=f&t=D1u9cXjLXGgvpHVA-0
coverage-type:
  - apply
audience:
  - Developer
  - Platform administrator
  - Tech lead
outsystems-tools:
  - odc studio
  - odc portal
isautopublish: true
helpids: 30804
---

# Apply a hotfix

Use this article to complete the full hotfix workflow, from starting the fix in ODC Portal to testing in a stage, deploying to production, and merging back to development.

<div class="info" markdown="1">

ODC supports hotfixing apps only. Hotfixing workflows, agents, and libraries is not supported.

</div>

## Prerequisites {#prerequisites}

To apply a hotfix end to end, you need the following:

* **AssetChange** permission to make code changes to the app.

* **StageView** permission to view the stages in your organization.

* **AssetDeploy** permission on at least one non-production stage to test the hotfix. If you can view production but cannot deploy to any non-production stage, the **Start a hotfix** option is disabled.

* **AssetDeploy** permission on the production stage to deploy the hotfix.

* At least one non-production stage in your pipeline. Without one, the **Start a hotfix** option isn't visible.

* ODC Studio 1.7.35 or later, build 11210 or later, to open hotfix mode. ODC Studio updates automatically by default, but some organizations turn off automatic updates. Before you start a hotfix, confirm your installed version.

## Start a hotfix {#start-a-hotfix}

You can start a hotfix using ODC Portal or directly from the command line. Choose the method that fits your workflow.

### Start a hotfix using ODC Portal {#start-a-hotfix-using-odc-portal}

To start a hotfix using ODC Portal, follow these steps:

1. In ODC Portal, go to **Create** > **Apps** and select the app you want to fix.

1. On the app detail screen, select the production stage and from the ellipsis, select **Start a hotfix**.

    ![App detail page with Production stage selected and Start a hotfix option in the menu](images/hotfix-start-pl.png "Production Stage Hotfix Menu")

1. Click **Start hotfix**.

    If your organization has more than one non-production stage, from the dropdown, select the stage where you'll validate the fix. With only one non-production stage, ODC selects it automatically and the dialog has no dropdown.

    Every time you publish, your revision overwrites the one deployed in that stage, affecting other users working there.

    ![Start hotfix dialog with stage dropdown showing multiple non-production stages](images/hotfix-stage-dropdown-pl.png "Start hotfix stage selection")

    ODC Studio opens in hotfix mode on the production revision. ODC creates a dedicated hotfix branch when you first publish, separate from ongoing development work in your main branch. When you publish, ODC deploys your changes to the selected stage for testing.

### Start a hotfix from the command line {#start-a-hotfix-from-the-command-line}

For automation or scripting, open ODC Studio in hotfix mode directly from the command line. ODC Studio automatically creates a hotfix branch on your first publish if one doesn't already exist.

Use the following command to start or continue a hotfix from a production revision:

```
ODCStudio.exe -hotfix -url <TENANT_KEY> -assetKey <ASSET_KEY> -revision <REVISION_NUMBER> -environmentKey <ENVIRONMENT_KEY>
```

Replace the following:

* `TENANT_KEY` with your tenant identifier
* `ASSET_KEY` with the app's asset key
* `REVISION_NUMBER` with the production revision number to fix
* `ENVIRONMENT_KEY` with the target non-production stage environment key

ODC Studio checks whether a hotfix branch already exists for the revision. If one doesn't exist, ODC creates the branch on your first publish. You can pass either the revision that originated the branch or the latest revision inside the branch.

#### Multiple simultaneous hotfixes {#multiple-simultaneous-hotfixes}

To create multiple simultaneous hotfixes for the same asset, manually create one branch for each hotfix using the Asset Repository API. For the API call, refer to [Create a hotfix branch](../../reference/apis/public-rest-apis/ci-cd-apis-use-cases/automate-hotfix.md#create-a-hotfix-branch). Then open ODC Studio with the branch key of that hotfix:

```
ODCStudio.exe -hotfix -url <TENANT_KEY> -assetKey <ASSET_KEY> -branchKey <BRANCH_KEY> -environmentKey <ENVIRONMENT_KEY>
```

This approach is useful when you need several simultaneous hotfixes, each on its own branch. Developers then work on different fixes independently.

## Fix the app in ODC Studio {#fix-the-app-in-odc-studio}

ODC Studio opens in hotfix mode with the production revision. Your app doesn't include changes made in development since that revision. Make your changes to fix the issue. Hotfix mode is intentionally restrictive to keep you focused on the fix.

## Publish the app {#publish-the-app}

Publishing in hotfix mode works differently from a regular 1-Click Publish. ODC publishes the fix directly to your non-production stage for testing, skipping the development stage.

1. In ODC Studio, click **1-Click Publish to {stage}**.

1. Enter a message describing the fix and click **Publish**.

    ![Publish with message dialog showing fix description](images/hotfix-publish-with-msg-odcs.png "Publish with Message")

1. Before ODC publishes, it analyzes the impact of deploying your changes on the stage. If it finds warnings, the publish continues. If it finds errors, the publish fails. Fix the errors and publish again.

    Your changes overwrite the current revision in that stage, immediately affecting other developers using it.

## Test and validate the hotfix in the stage {#test-and-validate-the-hotfix-in-the-stage}

Before the hotfix goes to production, test and validate it in the non-production stage to confirm it resolves the issue without introducing new problems. Anyone who can access the non-production stage can perform this validation, without needing ODC Studio access or the **AssetChange** permission required to make the fix itself. Your deployment immediately overwrites the revision in that stage, affecting other developers using it. If your app is a producer and you changed something consumers depend on, those changes affect them right away.

To test and validate the fix, follow these steps:

1. Open the deployed app in the non-production stage you selected the same way you usually access it.

1. Test the fix to verify it resolves the issue and doesn't introduce new problems.

1. Confirm the fix is ready for production.

## Deploy to production {#deploy-to-production}

When the hotfix is confirmed as working in the non-production stage, deploy it to production. This requires the **AssetDeploy** permission on the production stage, separate from the **AssetDeploy** permission on the non-production stage you used for testing.

1. In ODC Portal, go to **Deliver** > **Deployments**.

1. Select the app you're hotfixing.

1. Select the hotfix revision. The hotfix revision has a flame icon next to it.

1. Review the impact analysis to check for dependency issues that affect your app after deployment.

    ![Deployment to Production wizard showing the Analyze impact step](images/hotfix-deploy-to-prod-pl.png "Deployment to Production")

    ODC marks this deployment as not following the stage order because the hotfix revision wasn't deployed to every earlier stage. When a regular deployment later overwrites it, ODC shows a regression risk alert.

1. Click **Deploy now**.

    ODC deploys your fix to production. The deployment progress displays in real time.

## Continue working on a hotfix {#continue-working-on-a-hotfix}

To keep making changes before completing the hotfix, open it again with **Open in ODC Studio**. This requires **AssetChange** permission on the app plus **AssetDeploy** permission on the target stage. Any developer with these permissions continues the same hotfix, not only the one who started it.

## Complete your hotfix {#complete-your-hotfix}

Close your hotfix by choosing one of the following paths. You need **AssetChange** permission on the app:

| Situation | Action | Consequence |
| --- | --- | --- |
| The fix is complete and working in production. | Merge to Development | The fix becomes part of your next release and ongoing development. |
| You resolved the issue without this fix, or development doesn't need it. For example, a rollback or a disabled feature resolved the issue, development already has the same change, or the buggy code no longer exists in the latest revision. | Mark as solved | The hotfix closes without merging to development. If development doesn't already have the fix, a later deployment can overwrite it, and the bug can return. |

The key difference is whether your fix code remains in your codebase. If you don't merge the fix back, your development team's next release overwrites it. You can merge to development before or after promoting to production. Merging closes the open hotfix branch, which removes the [Ongoing hotfix](../deployment-inconsistencies.md#ongoing-hotfix) warning. It doesn't remove the [Revision didn't follow stage order](../deployment-inconsistencies.md#stage-order-revision) warning, because that warning reflects the deployment's history, not whether the branch is open.

## Merge the hotfix to development {#merge-the-hotfix-to-development}

Merge your hotfix to development to keep the fix in your codebase. The hotfix then becomes part of your next release. If you skip this step, the fix exists only in the stages where you deployed it. For example, it exists in the non-production stage where you validated it and in production, but not in development. When your team's next release deploys from development, it overwrites your production hotfix with the older development code, and the bug reappears.

To merge the hotfix:

1. In ODC Portal, go to the app details. In the hotfix banner, select **Merge to Development**.

    ![App details page with hotfix banner showing Merge to Development option](images/hotfix-banner-merge-pl.png "Hotfix Banner with Merge to Development")

    ODC Portal opens the merge flow in ODC Studio.

1. In ODC Studio, review the changes compared to the current development revision.

    ![Compare and Merge dialog comparing the development revision and the hotfix revision](images/hotfix-compare-merge-odcs.png "Compare and Merge")

1. Resolve any conflicting elements by selecting the changes you want to keep. For detailed merge conflict resolution steps, refer to [Merge the work](../../building-apps/merge/intro.md).

1. Click **Merge** to apply the selected changes to your local revision.

1. Click **1-Click Publish**.

    ODC integrates the hotfix changes with development and marks the hotfix as merged and closed. Your delivery pipeline returns to normal, and you can start a new hotfix for the app if needed.

## Mark the hotfix as solved {#mark-the-hotfix-as-solved}

When you mark a hotfix as solved, the hotfix closes without merging to development. Choose this path only in these scenarios:

* You resolved the issue another way, such as a rollback or a disabled feature.
* You already have the same change in development.
* You don't need the fix in development, because the buggy code no longer exists in the latest revision.

<div class="warning" markdown="1">

You can't reopen a closed hotfix, but you can merge its branch into any other open branch. If the incident requires attention again later, start a new hotfix. If you need to continue working on this fix, use **Open in ODC Studio** instead of closing.

</div>

To mark the hotfix as solved:

1. In ODC Portal, go to the app details and select **Mark as solved**.

    ![App details page with hotfix banner showing Mark as solved option](images/hotfix-banner-mark-solved-pl.png "Hotfix Banner with Mark as Solved")

    ODC closes the hotfix without merging changes to development.

<div class="info" markdown="1">

When you mark the hotfix as solved, it closes without merging to development. If development doesn't already have the fix, a later deployment can overwrite it, and the bug can return.

</div>

## Related resources {#related-resources}

For more information about the hotfix workflow and related topics, refer to:

* [Production hotfixes](hotfix-overview.md)
* [Hotfix deployments and stage order](hotfix-deployments-and-stage-order.md)
* [Automate a production hotfix](../../reference/apis/public-rest-apis/ci-cd-apis-use-cases/automate-hotfix.md)
* [Rollback apps](../rollback.md)
* [Deploying assets](../deploy-apps.md)
