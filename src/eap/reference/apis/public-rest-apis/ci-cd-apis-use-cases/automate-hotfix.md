---
guid: a8d01b99-d922-49a8-aa01-c2893973978f
isautopublish: true
locale: en-us
summary: OutSystems Developer Cloud (ODC) REST APIs automate production hotfixes with branches, release builds, staged validation, deployment, and merge-back.
figma:
coverage-type:
  - understand
  - apply
topic:
  - create-hotfix-branch-api
  - deploy-hotfix-api
  - identify-production-revision
app_type: mobile apps,reactive web apps
platform-version: odc
audience:
  - Developer
  - Platform administrator
  - Tech lead
tags:
  - 1-Click Publish
  - CI/CD
  - Deploy
  - Development lifecycle
  - REST
  - Testing
  - Workflows
outsystems-tools:
  - odc studio
  - odc portal
---

# Automate a production hotfix

To automate your hotfix workflow, use the ODC REST APIs. Create a hotfix branch, validate the fix in a non-production stage, and deploy it to production as part of your enterprise pipeline. You can create multiple active hotfixes for the same app. For standard hotfixes using ODC Portal and ODC Studio, refer to [Apply a hotfix](../../../../deploying-apps/hotfixing/hotfix-apply.md).

<div class="warning" markdown="1">

Hotfixing is an emergency mechanism for unblocking a production incident, not a routine development path. Use it only when you need to resolve a critical incident.

</div>

## Prerequisites {#prerequisites}

Before using the APIs to automate a hotfix, ensure that you have:

* [Generated an access token](../authentication/get-access-token.md) from an API client with these [permissions](../authentication/create-api-client.md#edit-permissions-of-api-client):

    * **Asset management** > **Change**

    * **Asset management** > **Open**

    * **Release management** > **Deploy assets**, scoped to your target stage

    * **Stage** > **View**

* The [key of the asset](select-revision-build.md#select) you're fixing, and the revision number currently deployed to the stage you're starting a hotfix from.

* At least one non-production stage in your pipeline, to validate the fix before deploying it to production.

* ODC Studio 1.7.35 or later, build 11210 or later, to open hotfix mode. ODC Studio updates automatically by default, but some organizations turn off automatic updates. Before you start a hotfix, confirm your installed version.

## Hotfix deployment flow {#hotfix-deployment-flow}

To resolve a production incident using a hotfix, complete the following high-level process:

1. [**Identify the running production revision.**](#identify-the-running-production-revision) Retrieve the exact revision identifier active in the production stage using the **Portfolio API**.

1. [**Create a hotfix branch.**](#create-a-hotfix-branch) Branch off the production revision using the **Asset Repository API**.

1. [**Implement and publish the fix.**](#implement-publish-fix) Open ODC Studio in hotfix mode on your branch, apply your code changes, and click **1-Click Publish** to upload, build, and deploy the fix to your non-production stage.

1. [**Validate in non-production.**](#validate-in-non-production) Test the fix in the non-production stage to confirm it resolves the issue.

1. [**Retrieve the release build.**](#retrieve-release-build) Get the build key for the validated revision using the **Build Operations API**.

1. [**Deploy to production.**](#deploy-to-production) Deploy the verified build to production to resolve the incident using the **Deployment Operations API**.

1. [**Complete the hotfix.**](#complete-the-hotfix) Merge the hotfix branch to development in ODC Studio, or mark it as solved using the **Asset Repository API**.

## Identify the running production revision {#identify-the-running-production-revision}

Determine the exact revision of the asset currently active in production. You can retrieve this information using ODC Portal or the Portfolio API.

### Identify the revision in ODC Portal {#using-odc-portal}

Navigate to **Deliver** > **Overview** and locate the running revision for your target asset.

### Identify the revision with the API {#using-the-api}

To retrieve the deployed asset details, send a request to the Portfolio API:

```
GET /api/portfolios/v2/deployed-assets?key={assetKey}&environmentKey={productionEnvironmentKey}
```

Locate and copy the active revision number from the API response payload.

## Create a hotfix branch {#create-a-hotfix-branch}

Create an isolated hotfix branch linked to the specific revision that needs to be patched.

Call the Asset Repository API to create a branch:

```
POST /api/asset-repository/v1/assets/{assetKey}/branches
```

In the request body, provide the branch configuration details:

```json
{
  "name": "hotfix-incident-123",
  "startedFromRevision": 1,
  "label": "hotfix",
  "description": "Hotfix branch to resolve critical production incident"
}
```

| Property | Type | Description |
| --- | --- | --- |
| name | String | The unique name of the hotfix branch. |
| startedFromRevision | Integer | The revision number currently active in production. |
| label | String (Optional) | Set to `hotfix`. Without this label, the branch still works but ODC Portal doesn't recognize it as part of your hotfix workflow. |
| description | String (Optional) | A summary explaining the hotfix purpose. |

## Implement and publish the fix {#implement-publish-fix}

To make your changes, open ODC Studio in hotfix mode on the hotfix branch that you created. Use the ODC Studio command line with the `-branchKey` parameter. For the command, refer to [Multiple simultaneous hotfixes](../../../../deploying-apps/hotfixing/hotfix-apply.md#multiple-simultaneous-hotfixes).

Apply your code changes to resolve the production incident, then click **1-Click Publish**, targeting the non-production stage. ODC Studio uploads your changes, generates a release build, and deploys that build to the stage in one action.

## Validate in non-production {#validate-in-non-production}

After 1-Click Publish deploys the fix to the non-production stage, perform functional, integration, and regression testing in that stage. Confirm the fix resolves the issue without introducing regressions.

## Retrieve the release build {#retrieve-release-build}

After you validate the fix, retrieve the release build that 1-Click Publish generated, so you can deploy it to production.

1. Get the latest revision in the hotfix branch:

    ```
    GET /api/asset-repository/v1/assets/{assetKey}/branches/{branchKey}/latest-revision
    ```

    The response contains the revision number that 1-Click Publish created.

1. Call the Build Operations API, filtering by the asset key, that revision, and the `Release` build type:

    ```
    GET /api/builds/v1/build-operations?assetKey={assetKey}&assetRevision={assetRevision}&byBuildType=Release
    ```

    The response contains the **buildKey** for the validated revision.

## Deploy to production {#deploy-to-production}

Once testing in a non-production stage confirms that the issue is resolved, deploy the hotfix build to production.

Call the Deployment Operations API, targeting your production stage:

```
POST /deployments/v1/deployment-operations
```

```json
{
  "operation": "Deploy",
  "assetKey": "90ba202b-10c8-4308-8f2e-0339be4c952f",
  "buildKey": "29cb7a52-7247-4bff-8bf8-4d16f0fe69ba",
  "revision": 10,
  "environmentKey": "<productionEnvironmentKey>"
}
```

<div class="info" markdown="1">

Production deployments of hotfixes bypass earlier stages and carry regression risk if someone later promotes another revision to production. ODC alerts you when this occurs. For more information about how to assess and manage regression risk, refer to [Hotfix deployments and stage order](../../../../deploying-apps/hotfixing/hotfix-deployments-and-stage-order.md).

</div>

When the deployment finishes, the fix runs in production and development work continues uninterrupted.

## Complete the hotfix {#complete-the-hotfix}

After the hotfix is deployed to production, merge it to development to keep the fix in your codebase, or mark it as solved if development doesn't need it. For more information about choosing between the two, refer to [Complete your hotfix](../../../../deploying-apps/hotfixing/hotfix-apply.md#complete-your-hotfix).

### Merge the hotfix to development {#merge-the-hotfix-to-development}

Merging a hotfix branch requires ODC Studio. Open ODC Studio with the `-mergeBranch` command:

```
ODCStudio.exe -mergeBranch -url <TENANT_KEY> -assetKey <ASSET_KEY> -branchKey <BRANCH_KEY>
```

Replace the following:

* `TENANT_KEY` with your tenant identifier
* `ASSET_KEY` with the app's asset key
* `BRANCH_KEY` with the key of the hotfix branch

ODC Studio opens the **Compare and Merge** window, comparing the development stage revision with the hotfix revision. Resolve any conflicting elements, then click **1-Click Publish**. ODC merges the changes into development and marks the hotfix branch as merged and closed.

To check the branch status, call the Asset Repository API:

```
GET /api/asset-repository/v1/assets/{assetKey}/branches/{branchKey}
```

### Mark the hotfix as solved {#mark-hotfix-solved}

If development doesn't need the fix, mark the hotfix as solved instead of merging it. Call the Asset Repository API:

```
PATCH /api/asset-repository/v1/assets/{assetKey}/branches/{branchKey}
```

```json
{
  "status": "Cancelled",
  "description": "The fix isn't applicable in the development revision, so there's no need to merge back."
}
```

ODC closes the branch without merging it to development.

## Related resources {#related-resources}

* [Production hotfixes](../../../../deploying-apps/hotfixing/hotfix-overview.md): the ODC Portal and ODC Studio hotfix experience this automates.
* [Apply a hotfix](../../../../deploying-apps/hotfixing/hotfix-apply.md): step-by-step instructions for the ODC Portal and ODC Studio workflow, plus command-line automation within ODC Studio.
* [Hotfix deployments and stage order](../../../../deploying-apps/hotfixing/hotfix-deployments-and-stage-order.md): regression risk assessment and validation approaches.
