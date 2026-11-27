---
guid: 2adb5414-8d03-4300-a146-7c142baa88bf
locale: en-us
summary: ODC human activity states — Running, Waiting, Open, Completed, Terminated, and Error — and how low-code APIs trigger transitions.
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=7710-272
coverage-type:
  - remember
  - understand
topic:
  - human-activity-states
app_type: mobile apps,reactive web apps
platform-version: odc
audience:
  - Developer
tags:
  - Business Processes
  - End-users
  - Events
  - Triggers
  - Workflows
outsystems-tools:
  - odc studio
  - portal
helpids:
isautopublish: true
---
# Human activity status definitions

At any given time, based on the progress of the human activity, the **HumanActivityNode** can be in one of the following statuses:

**Running** - The human activity is currently being executed, such as when a service action is retrieving data.

**Waiting** - The human activity waits for its **Close on** event, for example when an end user completes the task in your app, or for its **Close after timeout**, whichever happens first. When either one happens, the human activity closes and the workflow moves to the next step.

**Completed** - The human activity has finished, allowing the workflow to proceed to the next step.

**Terminated** - The human activity stops before it finishes because the workflow instance ends early, which happens when:

* The instance reaches a **Terminate** node.
* Someone terminates the instance in the Portal.
* An app calls the [ProcessTerminate](../../reference/system-actions/workflows.md#processterminate) action.
* The instance reaches the limit of 1,000 activities.

**Error** - The human activity encounters an issue, which can happen due to:

* A failure in the service action it depends on.
* Reaching the maximum number of retries without successful execution.
* Temporary problems, such as a service being unavailable.

**Open** - The human activity has been opened by an end-user but has not yet proceeded to execution.
  
## Modify human activity at runtime

At runtime from the ODC Studio, you can use the low-code APIs to do the following:

* [Manually assign or re-assign human activity to a different user](../../reference/system-actions/workflows.md#humanactivityassign)

* [Open a human activity](../../reference/system-actions/workflows.md#humanactivityopen)

* [Release a human activity from a user](../../reference/system-actions/workflows.md#humanactivityrelease)

Here's the human activity status transition diagram that depicts the state transitions as you execute the different low-code APIs or terminate the workflow or close the human activity.

![Diagram showing the state transitions of human activity in a workflow, including states like Running, Waiting, Open, Completed, Terminated, and Error, with transitions triggered by events and actions.](images/activity-status-transition-diag.png "Human Activity State Transition Diagram")

This diagram indicates the following:

* You can execute **HumanActivityOpen** API when the human activity node is in either **Running** or **Waiting** state. On execution of the API, the status of human activity node changes to **Open**.

* You can execute **HumanActivityAssign** API when the human activity node is in either **Open**, **Running**, or **Waiting** state. On execution of the API, the status of human activity node remains unchanged.

* You can execute **HumanActivityRelease** API when the human activity node is in either **Open**, **Running**, or **Waiting** state. On execution of the API, the status of human activity node status changes to **Waiting**.

* You can terminate the workflow at any time using **ProcessTerminate** API or from the portal. On execution of the API, any ongoing activities (except automatic activities) are interrupted and their status changes to **Terminated**. For detailed information, refer to [Terminate a workflow](terminate-workflow.md).

* You can trigger the **Close on** event when the human activity node is in either **Waiting** or **Open** state. When the event matches the node's conditions, the status of the human activity node changes to **Completed**. An event triggered before the workflow reaches the node, or while the node is **Running**, doesn't complete the node. For more information, refer to [How the Close on event ends a wait](add-wait.md#close-on-event-ends-wait).

## Related resources

* [Human activity in a workflow](add-human-activity.md)

* [Add human activity](add-human-activity-procedure.md)
