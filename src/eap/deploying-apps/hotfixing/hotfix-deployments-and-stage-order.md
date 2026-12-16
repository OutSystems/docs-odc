---
summary: When you deploy a hotfix to production, understand how deployments that don't follow the stage order work, and how ODC assesses regression risk in OutSystems Developer Cloud (ODC).
tags:
  - Best Practices
  - Deploy
  - Development lifecycle
  - Lifecycle
topic:
  - deploy-hotfix-production
guid: 8f2e1a4c-3b9d-4e7f-a1c2-5d8f9e6b3a4c
locale: en-us
app_type: mobile apps,reactive web apps
platform-version: odc
figma:
coverage-type:
  - understand
  - apply
  - evaluate
audience:
  - Architect
  - Developer
  - Platform administrator
  - Tech lead
outsystems-tools:
  - odc portal
isautopublish: true
---

# Hotfix deployments and stage order

A deployment doesn't follow the stage order when the revision hasn't been deployed to every earlier stage at the moment of the deployment. For example, deploying a revision directly to Production without deploying it to Development or Test first. The deployment remains marked as not following the stage order, even if the revision is later deployed to the earlier stages.

Deployments that don't follow the stage order occur with:

* Hotfixes. Every hotfix produces a deployment that doesn't follow the stage order.

* Direct deployments to later stages through platform APIs.

Redeploying an older revision from the normal pipeline is a rollback. If the revision you roll back to didn't follow the stage order, it still shows as not following the stage order. The next deployment shows any of the deployment inconsistency warnings.

## Example

A deployment that doesn't follow the stage order typically occurs when you deploy a hotfix or use platform APIs to bypass stages.

1. Revision 5 is running in production.

1. Development has Revision 7 in progress.

1. A bug appears in production. You start a hotfix from Revision 5. Your fix is published as Revision 8 to Test and later deployed to production. Both deployments are flagged as not following the stage order because Revision 8 hasn't been deployed to Development.

1. Later, someone deploys Revision 7 to Test. The regression risk alert shows that this overwrites Revision 8. If Revision 7 doesn't include the fix, the bug returns in Test and again in production when Revision 7 is promoted there.

This diagram illustrates what happens when a hotfix deployment doesn't follow the stage order and risks being overwritten.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#FFFFFF","primaryTextColor": "#0A141E","primaryBorderColor": "#686E76","lineColor": "#686E76","secondaryColor": "#F5F6FA","tertiaryColor": "#F5F6FA"}, "flowchart": {"nodeSpacing": 40, "rankSpacing": 100}}}%%

flowchart LR
    classDef process fill:#FFFFFF,stroke:#686E76,color:#0A141E
    classDef error fill:#FFFFFF,stroke:#BB1F00,color:#0A141E

    subgraph Dev["Development"]
        D7["Revision 7<br/>in progress"]:::process
    end

    subgraph Test["Test"]
        T8["Revision 8<br/>hotfix, started from Revision 5"]:::process
        T7["Revision 7<br/>overwrites Revision 8<br/>Regression risk"]:::error
    end

    subgraph Prod["Production"]
        P8["Revision 8<br/>hotfix, replaces Revision 5"]:::process
    end

    D7 ~~~ T8
    T8 -->|"(1) Hotfix deployed to production"| P8
    D7 -->|"(2) Later deployed to Test"| T7

    style T7 stroke:#BB1F00,stroke-width:2px
```

## Regression risk

A hotfix that doesn't follow the stage order risks being overwritten when someone deploys a regular revision to the same stage. ODC Portal alerts you when this occurs. The alert identifies which revision is being replaced and reminds you to ensure the incoming revision includes your fix. The alert is informational and doesn't block the deployment.

To prevent your hotfix from being overwritten, do one of the following before the next regular deployment:

* Merge the hotfix back to Development so the fix is part of the next release.

* Ensure the incoming revision includes the same fix.

## Deployment inconsistencies

When you deploy to a stage, ODC checks whether your deployment follows the stage order and whether an open branch or hotfix already exists there. If ODC detects a potential issue, it shows a warning and recommends actions. The warning is informational and doesn't block the deployment.

For the actions that each warning recommends, refer to [Ongoing hotfix](../deployment-inconsistencies.md#ongoing-hotfix) and [Revision didn't follow stage order](../deployment-inconsistencies.md#stage-order-revision).

## Related resources

For more information about the hotfix workflow and related topics, refer to:

* [Production hotfixes](hotfix-overview.md): the complete hotfix workflow and when to use a hotfix over a rollback.

* [Apply a hotfix](hotfix-apply.md): step-by-step instructions for applying a hotfix.

* [Automate a production hotfix](../../reference/apis/public-rest-apis/ci-cd-apis-use-cases/automate-hotfix.md): REST API approach to hotfixing with stage order validation.

* [Change the order of your stages](../../manage-platform-app-lifecycle/reorder-stages.md): customize the sequence stages in your deployment pipeline.
