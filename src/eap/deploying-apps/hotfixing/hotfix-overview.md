---
summary: OutSystems Developer Cloud (ODC) hotfixes cover branch-based fixes, stage validation, deployment risks, and merging to development.
tags:
  - Best Practices
  - Deploy
  - Development lifecycle
  - Lifecycle
  - Testing
guid: f75072a7-51b5-479b-b5d1-1c2184885659
locale: en-us
app_type: mobile apps,reactive web apps
platform-version: odc
figma:
coverage-type:
  - understand
  - apply
audience:
  - Architect
  - Developer
  - Platform administrator
  - Tech lead
outsystems-tools:
  - odc studio
  - odc portal
isautopublish: true
---

# Production hotfixes

A hotfix is an emergency fix for a production app. ODC Studio opens in hotfix mode with the production revision. ODC creates a dedicated hotfix branch when you first publish, separate from ongoing development work in your main branch. When you publish, ODC deploys your changes to the non-production stage you selected for testing.

Once the fix is validated in the non-production stage, you deploy it to production. You can then merge it back to development to persist the fix in your codebase and include it in your next release.

<div class="info" markdown="1">

ODC supports hotfixing apps only. Hotfixing workflows, agents, and libraries is not supported.

</div>

## Rollback or hotfix

When a bug or issue is discovered in a production app, first assess whether it needs immediate action. If it can wait for your next release, use your standard deployment process instead of an emergency procedure. If it can't wait, consider your options in order: disable the affected feature, roll back to a previous stable version, or fix the issue through your normal development pipeline. Use a hotfix as a last resort. Your decision depends on whether a code change is needed and whether the other options are viable.

ODC builds and compiles your app once, in the development stage, and every non-production and production stage runs that same compiled build. This build-once architecture means you can't publish a code change directly to production. A fix always starts in development and moves forward through the pipeline. A hotfix is the exception, since it lets you work backward from the production revision instead.

| Situation | Recommended action |
| --- | --- |
| The issue doesn't affect users yet, or it can wait for your next release. | Use your standard deployment process instead of an emergency procedure. |
| A feature toggle is available for the affected feature. | Disable the feature toggle to revert the change. No code or deployment required. |
| A recent deployment introduced the bug and an older version is safe to return to. | [Roll back](../rollback.md) to the previous version. No code change required. |
| You need to write new code to fix the issue, or rolling back would lose important recent changes. | Refer to [Apply a hotfix](hotfix-apply.md). |

## The hotfix workflow

If you decide a hotfix is needed, applying one involves these steps:

1. [Start a hotfix](hotfix-apply.md#start-a-hotfix) from the app details page in ODC Portal.
1. [Fix the app in ODC Studio](hotfix-apply.md#fix-the-app-in-odc-studio) using hotfix mode.
1. [Publish the app](hotfix-apply.md#publish-the-app) to the non-production stage for testing.
1. [Test and validate the fix in the non-production stage](hotfix-apply.md#test-and-validate-the-hotfix-in-the-stage) before deploying.
1. [Deploy to production](hotfix-apply.md#deploy-to-production) from ODC Portal. Review the impact analysis warnings before you deploy.
1. [Complete your hotfix](hotfix-apply.md#complete-your-hotfix) by choosing one of the following closure paths:
    * **Merge to Development:** the fix becomes part of your next release. Recommended for fixes you want to keep.
    * **Mark as solved** if the issue was resolved another way and you don't need this code fix.

Work in development continues uninterrupted throughout this process.

## Hotfix deployments and stage order

When you deploy a hotfix to production, the deployment doesn't follow the stage order because the revision didn't go through every earlier stage first. If someone later deploys a regular revision that overwrites the hotfix, ODC shows a regression risk alert. The alert is informational and doesn't block the deployment.

For more information about deployments that don't follow the stage order and regression risk, refer to [Hotfix deployments and stage order](hotfix-deployments-and-stage-order.md).

## Known limitations

Keep the following in mind when applying a hotfix:

### ODC Studio scope in hotfix mode

While in hotfix mode, ODC Studio is deliberately restricted to focus on the one fix. You can't open other revisions, navigate between apps, switch organizations, or change the app name.

Features that only work on Development are also disabled, for example, view data, aggregate preview, and test SQL. Debugging is also disabled. The debugger pane stays visible, but its controls are unavailable.

Validate your fix using manual testing or other approaches instead. This intentional scope prevents you from accidentally deviating mid-incident.

### Other limitations

Keep the following in mind when applying a hotfix:

* ODC Portal limits you to one active hotfix per app at a time. You must close the current hotfix before starting a new one. If you're automating hotfixes with APIs, you can create multiple active hotfixes for the same app.

* When you test the hotfix in the non-production stage, your test runs against that stage's existing data. Other users also use this stage, so your deployment affects their work.

* In hotfix mode, Studio doesn't automatically refresh app dependencies and libraries. Your app uses the versions from the production revision. You can manually refresh dependencies, all at once or one at a time, and that refresh uses the version in the stage you're deploying to.

* Hotfixes must be merged back to development to persist in your codebase. If you close the hotfix without merging it back, the next development release overwrites the fix in production, and the bug can return.

* Hotfixes are not supported for workflows, agents, or libraries.

* You can't navigate between an app and its dependencies while in hotfix mode. To troubleshoot an issue spanning multiple assets, use the regular development environment first. Debugging is available there. Then start a separate hotfix for each asset that needs a fix.

* From ODC Portal, you can't deploy a revision to a stage that's running a higher revision number than the one you're deploying.

## Next steps

* To apply a hotfix end to end, refer to [Apply a hotfix](hotfix-apply.md).

## Related resources

* [Hotfix deployments and stage order](hotfix-deployments-and-stage-order.md): deployments that don't follow the stage order and regression risk assessment.

* [Automate a production hotfix](../../reference/apis/public-rest-apis/ci-cd-apis-use-cases/automate-hotfix.md): alternative workflow for automating hotfixes.
