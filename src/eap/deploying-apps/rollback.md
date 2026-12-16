---
summary: OutSystems Developer Cloud (ODC) rollback lets you restore a previous app revision in ODC Portal when a deployment causes dependency issues.
tags:
  - Deploy
  - Development lifecycle
  - Troubleshooting
guid: 340707ce-9540-4d8e-a025-aba9119da926
locale: en-us
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/design/B7ap11pZif6ZobXV6HC1xJ/Deploy-your-apps?node-id=3496-71&t=XDhAhNM4YGofhRUm-1
coverage-type:
  - understand
  - apply
  - unblock
topic:
  - rollback-app-version-odc
  - rollback-revision-constraints
audience:
  - Developer
  - Platform administrator
outsystems-tools:
  - odc portal
isautopublish: true
---
# Rollback apps

When apps have dependencies, managing revisions and versions is critical to ensure stability. An update to one app can unintentionally cause errors in another app, especially when dependencies exist between apps. Rolling back is necessary when an update introduces issues, such as compatibility problems between dependent apps. If an app crashes or behaves unexpectedly after an update, rolling back to a previous revision is the fastest way to restore functionality.

Versioning allows you to manage backward compatibility, control changes, and roll an app back in case of deployment issues. This ensures smoother and more predictable updates.

![Diagram of rolling back an app in ODC Portal example](images/rollback-asset-diag.png "ODC Portal App Rollback Diagram")

For example, consider App A, which depends on App B. You publish a new revision of App B, which causes deployment inconsistencies with App A. To fix this, you must roll App B back to a previous revision.

<div class="info" markdown="1">

In a multi-portfolio organization, refer to [Asset deployment with multiple portfolios](../manage-platform-app-lifecycle/portfolios/portfolios-deploy-assets.md).

</div>

## Revision availability for rollback

When you roll back an app, you can only select revisions that were deployed to the previous stage. If a revision was never deployed to that stage, you can't select it for rollback.

### Example

You have a pipeline with Development → QA → Production. Version 1.0.0 was deployed directly to Production before QA was added to the pipeline. When you try to roll back Production to version 1.0.0, you can't roll back to it because it was never deployed to QA.

### Roll back a revision that skipped stages

To roll back to a revision that wasn't deployed to the previous stage, deploy it to that stage first, then roll back using the standard procedure.

## Roll back an app

To roll an app back, follow these steps:

1. Go to the ODC Portal and select **Deployments**.

1. From the **Deploy to** dropdown, select the stage to which you want to deploy your app.

1. Select the app you want to deploy.

1. Select the revision you want to roll back to and select **Continue**.

1. To roll back the app, select **Deploy Now**.

For more information about deploying assets, refer to [Deploying assets](deploy-apps.md).

If rolling back isn't an option and you need to make a code change to fix the issue, refer to [Production hotfixes](hotfixing/hotfix-overview.md).
