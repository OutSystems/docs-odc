---
summary: OutSystems Developer Cloud (ODC) workflows automate business processes using a visual editor with event or schedule triggers, human activities, and decisions.
tags:
  - Business Processes
  - Debugging
  - Events
  - Triggers
  - Troubleshooting
  - Workflows
locale: en-us
guid: 70b986e2-cd07-48a6-92c0-e57751112bb7
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=5633-900
audience:
  - Developer
outsystems-tools:
  - odc portal
  - workflow builder
topic:
  - manage-workflow-errors
  - manage-workflow-history
  - search-workflow-editor
coverage-type:
  - understand
  - apply
  - evaluate
isautopublish: true
---

# Workflows in ODC

With Workflows, you can design, implement, and automate [business processes](business-processes.md) such as vacation approval, loan approval, or order management and integrate them in your apps. A workflow is a repeatable process consisting of tasks to be completed in a specific sequence. Workflows introduce automation in your apps by allowing you to design and implement repeatable business processes, automating tasks and interactions that would otherwise require manual intervention. For detailed information about how to implement workflows in ODC, refer to [Implement workflows](workflow-components.md).

A workflow starts from an event in an ODC app or on a schedule. For detailed information about how to create, trigger, and handle events, refer to [Implement events](../../building-apps/events/implement-events.md). To start a workflow at recurring times, such as a daily inventory reconciliation or a month-end report, use a schedule. For more information, refer to [Start a workflow](start-workflow.md#schedule-trigger).

Here are some examples of events that can trigger a workflow:

* Approval Request: An employee submits a time-off request, initiating a workflow for manager approval and updating their leave balance.

* Online Form Submission: A customer fills out a contact form on a website, triggering a workflow to  send an automated welcome email.

* Order placement: A customer places a new order in an e-commerce system, triggering a workflow for order fulfillment, inventory update, and shipping notification.

The diagram below illustrates how clicking the Submit button on a Loan Request screen in an ODC app triggers the LoanRequest event, initiating the loan approval workflow in the Workflow Editor.

 ![Diagram showing the workflow process from an ODC app triggering a loan request event to the workflow editor processing the event through various nodes.](images/workflow-overview-diag.png "Workflow Overview Diagram")

Here's a video providing a concise overview of workflows.

<iframe src="https://player.vimeo.com/video/1027587143" width="750" height="422" frameborder="0" allow="autoplay; fullscreen" allowfullscreen="">This video provides a concise overview of ODC workflows</iframe>

## Key features

Workflows enable you to integrate the business processes in your ODC apps.

With workflows, you can:

* Reduce manual effort and errors by streamlining tasks that require human intervention, such as approvals or document reviews.

* Improve operational efficiency by automating repetitive tasks and notifications, ensuring faster response times and consistent execution.

* Increase process flexibility by enabling multiple conditional paths, so you can easily adapt business processes based on specific criteria. For example, you can route your loan application business process to separate paths based on whether the loan documents were approved or rejected.

* Scale business operations by supporting high volumes of workflow instances and automating complex, multi-step processes.

## Use cases

Here are some use cases where you can use workflow for automation:

* Expense approval

* Vacation approval

* Fleet management

* Complaint management

* Loan approval

* Invoice approval

* Travel reimbursement

## Workflow editor {#using-workflow-editor}

ODC provides a **workflow editor**, a visual web-based tool for implementing workflows. You can access the workflow editor from the ODC Portal. You implement workflows as a type of asset similar to ODC apps and libraries with an independent lifecycle.

![Screenshot of the workflow editor interface in ODC, showing a workflow with nodes for start, human activity, decision, automatic activity, and end.](images/workflow-editor-pl.png "Workflow Editor Interface")

<div class="info" markdown="1">

To use workflows you need the requisite **Asset management** permissions. To get them, contact the administrator of your ODC organization.

</div>

With workflow editor, you can:

* Implement your workflow using a set of nodes such as **Start**, **End**, **HumanActivity**, **AutomaticActivity**, **Go to a flow step**, and **Decision**. For detailed information, refer to [Implement workflows](workflow-components.md).

* Select service actions and events to exchange data between the app and the workflow.
For example, while implementing a human activity in a workflow, you can select a service action from the app to retrieve the manager's user ID. You can then use that user ID to assign human activity to the manager within the workflow.

* Import and export workflows to share within your organization and with external partners.

* Switch between the default summary view for comprehensive understanding of workflows and the iconified view for a high-level structure. In the summary view, for each node in the workflow you are provided detailed information such as events triggered, conditions configured and service actions invoked. The iconified view displays only the icon of each node.

### Search in workflow editor

Workflow editor provides search capability which is a single point of entry for various commands and searches simplifying editing and navigation of complex workflows.
With search, you can do the following:

**Search and execute commands**: In addition to in-built commands, you can also search for a specific flow step (activity) or properties within your workflow.

**Edit properties**: Edit a specific expression or an outcome in the corresponding panel or editor.

**Add new flow-steps**: Select a flow-step and type add. A list of flow-steps to be added appears, allowing you to insert them into your workflow.

### Workflow revisions {#managing-workflow-revisions}

The workflow editor includes revision history to help you track, manage, and restore previous revisions of your workflows. For more information about how revisions work for workflows, refer to [Revisions](../publishing/revisions.md#workflows).

With revisions history, you can:

* **View past workflow revisions**: Access the full history of all published workflow revisions, including revision number, publication date, and publisher

* **Discard or restore workflow changes**: Easily discard unpublished workflow changes or restore the workflow to any previous published revision.

### Errors in the workflow editor {#managing-errors-in-workflow-editor}

The workflow editor includes a centralized **notification** panel to help you identify, locate, and resolve issues in your workflows.

#### Access the notification panel

The editor tracks errors in real-time as you build. You can monitor and access them through the following UI elements:

![Screenshot of the workflow editor in ODC, highlighting the notification panel with a list of errors and their details.](images/notification-panel-pl.png "Workflow Notification Panel")

* **Notification icon**: Located in the workflow editor, this icon displays a numeric badge indicating the total number of errors currently in the workflow (1).
* **Notification panel**: Click the **Notification** icon to expand the bar and reveal a detailed list of all active errors (2).

#### Navigate and resolve errors

The **notification** panel eliminates manual searching within large workflows. Interact with the panel to speed up your debugging process:

* **Search and filter**: Use the search bar in the panel to find specific errors by **Activity**, **Property** or **Message**.
* **Inspect details**: View the specific cause of the error.
* **One-click navigation**: Click the **Open Notification Detail** icon next to any error. The editor automatically:
    * Focuses and centers the affected node on the canvas.
    * Opens the properties configuration panel.
    * Highlights the specific property field that requires attention.
* **Real-time updates**: As you resolve issues, such as selecting a missing event or fixing a broken expression, the error count in the notification badge decreases automatically.

## Compare workflow revisions

When a workflow has multiple published revisions, you can compare your work with another revision side by side. Color coding highlights additions, deletions, modifications, and conflicts. When the two revisions have no conflicts, you can merge them and keep the changes from both, instead of keeping one revision and discarding the other.

For more information, refer to [Compare workflow revisions](compare-versions.md).

## Key considerations for implementing workflows

Here are some points to consider as you implement workflows in ODC:

* **Workflows are loosely coupled** to apps and consume only shareable elements, such as events, service actions, and screens, from apps whose sharing rules let the workflow use them. To learn more about strong and weak dependencies, refer to [Understanding strong and weak dependencies](../reuse/intro.md).

* **Workflows are always consumers** and not producers. What a workflow can use follows the sharing rules of the producers it references. For more information, refer to [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).

* **Workflows can be implemented, tested, and deployed across stages independent of ODC apps and libraries**. Because they rely on the shareable elements of apps, they are subject to impact analysis. For detailed information about deploying workflows, refer to [Deploying assets](../../deploying-apps/deploy-apps.md).  

* **Workflows can have** [**multiple revisions**](../../deploying-apps/deploy-apps.md#workflow-revisions) **running simultaneously in the same stage**, and every revision can have one or more instances of the workflow in execution. An instance is a unit of execution of a workflow. Each instance can run up to 1,000 activities. Every node an instance runs counts as one activity, and a node that runs again, for example after a **Go to a flow step** node, counts again. When an instance tries to run more than 1,000 activities, ODC terminates the instance and its status changes to **Terminated**. You can't retry an instance that ODC terminated. Design loops to finish well before the limit.

    <div class="info" markdown="1">

    In the development stage, you can only have instances running in the last five revisions. For example, if there are five revisions (revisions 1 to 5) in the development stage with active instances running in each one, once revision six is created, all active instances running in revision one are terminated immediately. There is no limit to the number of revision instances for the QA and production stages.

    </div>

* **Workflows are portfolio-scoped**: If your organization uses [portfolios](../../manage-platform-app-lifecycle/portfolios/portfolios-overview.md), each workflow belongs to one portfolio. Workflows consume events, screens, roles, and service actions from apps in the same portfolio, and only the elements that the sharing rules of those apps allow. To share logic across portfolios, use [libraries](../libraries/libraries.md).

## Known constraints

* Workflows **don't support real-time collaboration**, meaning multiple users can't edit a workflow simultaneously. However, basic conflict detection is supported. If a newer revision of a workflow exists in Development, you're notified when you open it or try to publish your changes.

* There is **no debugger** for workflows. However, you can monitor the workflow's current state in the portal in near real-time.

## Related resources

### Implement workflows

* [Getting started](using-workflows.md)

* [Implement workflows](workflow-components.md)

* [Troubleshooting workflows](troubleshooting-workflows.md)

* [Deploy workflows](../../deploying-apps/deploy-apps.md)

### Online training

* [Building workflows in ODC](https://learn.outsystems.com/training/journeys/building-workflows-in-odc-2690)
