---
summary: "OutSystems Developer Cloud (ODC) workflows: build with the workflow editor in ODC Portal, trigger via events or schedules, test instances, and deploy."
tags:
  - Deploy
  - Events
  - Testing
  - Triggers
  - Workflows
locale: en-us
guid: bf3e06e7-81ec-4d0c-bc77-00bb33dbe9ed
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=5631-781
audience:
  - Developer
outsystems-tools:
  - odc portal
  - workflow builder
coverage-type:
  - apply
topic:
  - create-workflow
  - deploy-workflow
  - test-workflow
isautopublish: true
---

# Getting started

To implement your workflow, use the workflow editor, a web-based editor accessible from the ODC Portal, where you have access to a set of low-code nodes that will help you implement the workflow. You can integrate your workflows into your apps through events or service actions. An event or a schedule starts the workflow execution. Workflows can consume business logic from events or service actions to gather information for decision-making activities in the workflow.

<div class="info" markdown="1">

Workflows support [basic input parameters](../data/data-types.md) except binary data type. Parameters with the text data type support a maximum of 2000 characters. For more information about built-in functions available for Workflows, refer to, [Built-in functions for workflows](built-in-functions.md).

</div>

A workflow starts from an event in an ODC app or on a schedule. For example, if you are implementing a loan approval workflow, you can trigger the workflow when you receive a new loan request by choosing the **NewLoanapplication** event from the ODC app for the **Start** node. To start a workflow at recurring times, select a schedule for the **Start** node instead. For more information, refer to [Start a workflow](start-workflow.md).

## High-level process for using workflows in your app

The following diagram shows the high-level process of integrating workflows into your ODC apps.

![Diagram of high-level process for using workflows in your app](images/workflow-high-level-process-diag.png "High-level process for using workflows in your app")

### Step 1: Implement a workflow

To implement a workflow, follow these steps:

1. Log into the ODC portal.

1. Go to **Workflows**.

1. Click **Create workflow**.

    You are brought to the web-based workflow editor.

    <div class="info" markdown="1">

    In a multi-portfolio organization, the workflow is created in the currently selected portfolio. You can't move a workflow to a different portfolio after creation.

    </div>

1. Enter a name for the workflow.

    <div class="info" markdown="1">

    The workflow name must be unique. It can't have the same name as another workflow or an app.

    </div>

1. From the workflow editor, beginning at the **Start** node, select the event or the schedule that triggers the workflow.

1. Continue adding steps to the workflow until you reach the End node.

    For each element in a workflow, select the service action or event implemented in the app.

1. Publish the workflow.

For detailed information on how to use different nodes in  your workflow, refer to the following:

* [Start a workflow](start-workflow.md)

* [End a workflow](end-workflow.md)

* [Add human activity](add-human-activity.md)

* [Add automatic activity](add-automatic-activity.md)

* [Add decisions](add-decisions.md)

* [Go to a flow step](go-to-previous-step.md)

### Step 2: Test the workflow

Before deploying the workflow, you can test it by triggering its execution from the app.

The workflow details, including any errors, can be viewed from the **Instances** tab in the Portal.

<div class="info" markdown="1">

OutSystems recommends testing the workflow in a test app rather than in the production app to avoid disrupting the production app with changes made in the workflow.

</div>

### Step 3: Deploy the workflow and app

To deploy your workflow and app, follow these steps:

1. Deploy the app to the QA stage.

    <div class="info" markdown="1">

    Before the app is deployed, an impact analysis is performed in the background. For more information, refer to [Understanding the impact analysis report](../../deploying-apps/deploy-apps.md#understanding-the-impact-analysis-report).

    </div>

1. Deploy the workflow to the QA.

    <div class="info" markdown="1">

    Before the workflow is deployed, an impact analysis is performed in the background. For more information, refer to [Understanding the impact analysis report](../../deploying-apps/deploy-apps.md#understanding-the-impact-analysis-report).

    </div>

1. After acceptance testing, deploy the app and workflow to the Production stage.

## Next steps

* [Start a workflow](start-workflow.md)

* [Start a workflow based on specific conditions](add-conditional-start.md)

## Related resources

* [Workflows in ODC](workflows-in-odc.md)

* [Implement workflows](workflow-components.md)

* [Troubleshooting workflows](troubleshooting-workflows.md)

* [Deploy workflows](../../deploying-apps/deploy-apps.md)
