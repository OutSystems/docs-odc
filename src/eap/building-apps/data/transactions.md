---
summary: OutSystems Developer Cloud (ODC) database transactions cover request scope, commits, rollbacks, and Exception Handler behavior.
tags:
  - Data
  - Data Integrity
  - Events
  - External Databases
  - Logic
  - Timers
  - Triggers
locale: en-us
guid: 5ae671ac-5e82-48c4-9ed3-b83d9b66e171
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
audience:
  - Developer
  - Architect
outsystems-tools:
  - odc studio
coverage-type:
  - understand
topic:
  - abort-transaction-behavior
  - request-transaction-scope
  - service-action-rollback
isautopublish: true
---

# Database transactions in ODC

ODC groups the changes that your server-side logic makes to the OutSystems database into transactions. Which changes persist after an exception depends on whether an Exception Handler catches the exception and on which operations run in their own transactions.

## Request transactions

ODC starts a transaction for the OutSystems database at the start of each server request. All server-side logic in the request shares that transaction, including the server actions that the logic calls.

The following logic runs as a separate server request, with its own transaction:

* Each call from client logic to a server action, and each data action or aggregate that a screen or block fetches.
* Each run of a Timer.
* Each call to a service action, which runs in the app that exposes the service action.
* Each run of an event handler.

A client action that calls two server actions runs two transactions. An exception in the second server action doesn't roll back the changes of the first one.

## Commits and rollbacks

ODC ends the transaction of a request in one of the following ways:

* **The request ends without an exception**: ODC commits the changes.
* **An exception isn't caught**: ODC rolls back the changes that the request hasn't committed.

To commit changes before the request ends, use the **CommitTransaction** action in server-side logic. ODC starts a new transaction after the commit, and a later rollback doesn't undo the committed changes. For example, commit before an aggregate that combines OutSystems entities and external entities reads the changed data. For more information, refer to [Data mashup transactions](fetch-data/transactions-data-mashup.md).

To roll back changes without an exception, use the **AbortTransaction** action in server-side logic. It rolls back the changes that the request hasn't committed, the same way as an Exception Handler with **Abort Transaction** set to **Yes**. Database changes that the logic makes after **AbortTransaction** are part of a new transaction.

## Rollback in exception handlers

When an Exception Handler in server-side logic catches an exception, its **Abort Transaction** property sets what happens to the changes that the request made before the exception:

* **Yes**: The handler rolls back only the changes to the OutSystems database that the request hasn't committed. These are the changes made since the request started or since the last **CommitTransaction**. The rollback includes the changes made by the actions that called the current action. This is the default value.

* **No**: The handler keeps the changes. If the request then ends without another exception, ODC commits them.

Database changes that the handler flow makes after the rollback are part of a new transaction. ODC commits them when the request ends without an exception. A handler with **Abort Transaction** set to **Yes** can still write an error record.

## Transactions outside the request

Some operations run in their own transactions. The rollback of the request and the **Abort Transaction** property don't undo the changes that these operations commit.

### External entity transactions

Each read or write to an external entity runs in its own transaction. ODC commits a write to an external entity when the write ends. To undo a committed write after a later step fails, add logic to the Exception Handler, such as a write that reverts the change. For scenarios that combine writes to external entities and the OutSystems database, refer to [Transactions in external entities](fetch-data/transaction-external-entities.md).

### Service action transactions

A service action runs in its own transaction, in the app that exposes it. When the service action ends successfully, ODC commits its transaction, and the consumer app can't roll it back. When the service action ends with an exception, ODC rolls back the changes that the service action hasn't committed.

When a call to a service action times out, the consumer app receives an exception that only an **All Exceptions** handler catches, but the timeout doesn't always stop the service action. If the service action then ends successfully, ODC commits its changes. Before the consumer app retries the call or undoes its own work, check whether the service action made its changes.

The changes of the consumer app follow the consumer's own request transaction. If the consumer app doesn't catch the exception, ODC rolls back the consumer's changes. If an Exception Handler in the consumer app catches it, the handler's **Abort Transaction** property sets what happens to the consumer's changes. For how exceptions reach the consumer app, refer to [Exceptions in service actions](../../app-architecture/service-actions.md#exceptions-in-service-actions).

### Timer transactions

When the action of a Timer ends without an exception, ODC commits the changes. When an exception leaves the action, ODC rolls back the changes since the last commit and retries the Timer. For more information, refer to [Timers timeout](../timers/intro.md#timers-timeout).

### Event handler transactions

When an event handler ends successfully, ODC commits its changes. When the handler ends with an exception, ODC rolls back the changes that the handler hasn't committed and delivers the event again, up to the maximum number of retries. ODC does the same when it stops a handler that runs longer than 2 minutes. For more information, refer to [Properties of ODC events](../events/events-properties.md).

## Operations that run before the commit

Some operations take effect when the flow reaches them, before ODC commits the transaction. If the request then ends with an exception, ODC rolls back the database changes, and the operation still takes effect:

* **Trigger Event**: ODC sends the event when the flow reaches the **Trigger Event** element. To send an event only after the data is saved, place **Trigger Event** after the last step that can fail and after **CommitTransaction**. For more information, refer to [Implement events in ODC](../events/implement-events.md).

* **Wake&lt;TimerName&gt;**: ODC sends the request to run the Timer when the action runs. To make the Timer work with committed data, call **Wake&lt;TimerName&gt;** after **CommitTransaction**. For more information, refer to [Create and run Timers](../timers/timer-create-run.md).

Database events work the other way. ODC triggers a database event only after the transaction that changes the record commits. For more information, refer to [Database events](../events/database-events.md).

## Related resources

The following pages describe related behavior:

* [Handling exceptions](../handling-exceptions/handle-exceptions.md)
* [Database transaction isolation level](../../reference/isolation.md)
