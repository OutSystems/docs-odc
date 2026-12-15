---
summary: OutSystems Developer Cloud (ODC) workflow wait activity pauses execution for close-on events, matching conditions, or a configured timeout.
tags:
  - Business Processes
  - Events
  - Workflows
locale: en-us
guid: 55439e03-d90e-46f7-aac5-1cc0d1c42c90
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
coverage-type:
  - apply
audience:
  - Developer
outsystems-tools:
  - odc studio
  - odc portal
topic:
  - add-wait-activity-odc
isautopublish: true
---

# Add wait

When implementing your workflow, you can include a **Wait** node in your workflow that puts your workflow execution on hold until the **Close on** event occurs and certain configured conditions are met  or the **Close after timeout** is reached.

When the **Close on** event occurs, and the configured conditions are met, the wait ends, and the workflow moves to the next step. For example, in a loan approval workflow, you can include a wait in a workflow until the credit score of a user is revised to a certain value and DocsVerified=OK. Once the credit score reaches a certain threshold and all documents are verified, the wait ends, and the workflow moves to the next step.

**Note**: A wait activity completes when either the Close On Event occurs or the Close after timeout is reached, whichever occurs first.

To include wait in a workflow, follow these steps:

1. From your workflow editor, click the (+) icon between two nodes and select the **Wait** process node.

    ![Workflow editor showing the selection of the Wait process node from the add flow step menu.](images/select-wait-we.png "Selecting the Wait Node")

1. Enter the following details in the sidebar:

    ![Configuration panel for the Wait node with options to add a description, set the Close on event, and define the Close after timeout.](images/wait-panel-we.png "Wait Node Configuration Panel")

    a. **Add description**: (Optional) Brief description of the wait and why it is needed in the workflow.

    b. **Close on**: (Mandatory) Select the event and define the conditions required to end the wait. You can specify one or more conditions for each event.

    * The left side of each condition is always one of the event's input parameters.

    * On the right side, you can select either a literal value or a value from a drop-down list.

    * The condition is considered true when the left side equals the right side.

    If multiple conditions are defined, they are combined using the AND operator and evaluated together as True or False.

    c. **Close after timeout**: (Optional) Set the timeout duration. You can choose from predefined time units (days, hours, minutes, and seconds), or you can define your own custom timeout expression.

Once the event occurs and the conditions are met or the **Close after timeout** is reached, the wait ends, and the workflow moves on to the next step.

## How the Close on event ends a wait {#close-on-event-ends-wait}

A wait starts listening for its **Close on** event when the workflow instance reaches the **Wait** node. At that moment, ODC evaluates the right side of each condition and keeps the result. Later changes to the data that the right side uses don't change the condition.

An event that occurs before the instance reaches the **Wait** node doesn't end the wait, and ODC doesn't keep the event for later. The wait ends only when the event occurs after the wait starts listening, or when the wait reaches its **Close after timeout**. If your app can trigger the event before the workflow reaches the wait, set a **Close after timeout** so that the wait doesn't stay open with no event to end it.

When the event occurs, ODC compares the event's input parameters with the conditions of every wait that's listening for that event, in all instances of the workflow:

* Every wait whose conditions all match ends, and its workflow instance moves to the next step.
* A wait whose conditions don't match keeps waiting for the next occurrence of the event or for its **Close after timeout**.
* A wait without conditions matches any occurrence of the event. One event ends that wait in every instance that's waiting on it.

Human activities follow the same rules for their **Close on** event.

## Next steps

* [Add human activity](add-human-activity.md)

* [Add automatic activity](add-automatic-activity.md)

* [Add decisions](add-decisions.md)

## Related resources

* [Implement SLAs in a workflow](sla-workflow.md)

* [Troubleshooting workflows](troubleshooting-workflows.md)

* [Deploy workflows](../../deploying-apps/deploy-apps.md)
