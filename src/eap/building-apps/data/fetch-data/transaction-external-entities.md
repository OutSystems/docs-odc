---
summary: ODC external entity transactions commit or roll back per request, while Exception Handlers control changes to the OutSystems database.
tags:
  - Data
  - Data Integrity
  - Entities
  - External Databases
  - Logic
  - Troubleshooting
guid: 05934d09-1852-40c7-8b4f-cafd0f93f2a3
locale: en-us
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?m=auto&node-id=5793-56&t=8QR9a9sOWlPpPeDd-1
audience:
  - Developer
outsystems-tools:
  - odc studio
  - mentor studio
coverage-type:
  - understand
  - apply
  - evaluate
topic:
  - external-entity-behavior
isautopublish: true
---

# Transactions in external entities

OutSystems Developer Cloud (ODC) creates separate connections and transactions for each external system. You control transactions for the OutSystems database but not for external systems. Each external entity request is either committed or rolled back. Each request, whether a read or write operation to an external entity, is executed within its own dedicated transaction.

Use an Exception Handler to:

* Catch all database errors using the Database Exception type.

* Roll back or keep the changes to the OutSystems database, with the **Abort Transaction** property. For more information, refer to [Rollback in exception handlers](../transactions.md#rollback-in-exception-handlers).

ODC runs the changes to the OutSystems database in one transaction for each server request. All server actions in the request share the transaction, and ODC rolls it back when an exception isn't caught. For more information, refer to [Database transactions in ODC](../transactions.md).

![Diagram showing multiple transactions in OutSystems Developer Cloud Studio.](images/multiple-transaction-intro-odcs.png "Multiple Transactions in ODC Studio")

Service actions also run in their own transactions. Your logic can't roll back a service action that ends successfully. For more information, refer to [Service action transactions](../transactions.md#service-action-transactions).

To learn more about transactions in data mashup, refer to [Data mashup transactions](transactions-data-mashup.md).

## Scenarios when working with transactions

The following scenarios show what ODC commits and rolls back when a write fails in a flow that uses external entities.

### Error in first `ExternalWrite`

ODC aborts the request in the first node and writes nothing using `ExternalWrite`. You can use an Exception Handler to catch the database exception.

![Diagram showing an ExternalWrite error at the start in OutSystems Developer Cloud Studio.](images/start-externalwrite-odcs.png "ExternalWrite Error at Start")

### Error in `ExternalWrite` after `LocalWrite`

`LocalWrite` is successful, but `ExternalWrite` fails. If an Exception Handler catches the exception, its **Abort Transaction** property sets what happens to the `LocalWrite`. For more information, refer to [Rollback in exception handlers](../transactions.md#rollback-in-exception-handlers).

If you don't use an Exception Handler, `LocalWrite` is rolled back automatically.

![Diagram showing a LocalWrite followed by an error during ExternalWrite in OutSystems Developer Cloud Studio.](images/localwrite-externalwrite-odcs.png "LocalWrite and ExternalWrite Error")

### Error in second `ExternalWrite`

The first `ExternalWrite` is successful, but the second `ExternalWrite` fails.

ODC already committed the first `ExternalWrite`, and you can't roll it back. You can use an Exception Handler to catch the database exception. For the `ExternalWriteWithError`, you can add logic to the Exception Handler, such as logging the error or reverting the successful `ExternalWrite`.

![Diagram showing an error during the second ExternalWrite in OutSystems Developer Cloud Studio.](images/second-externalwrite-odcs.png "Second ExternalWrite Error")

### Error in last `ExternalWrite`

The first `ExternalWrite` and second `LocalWrite` are successful, but the last node fails. ODC doesn't roll back the first `ExternalWrite`. If an Exception Handler catches the exception, its **Abort Transaction** property sets what happens to the `LocalWrite`. For more information, refer to [Rollback in exception handlers](../transactions.md#rollback-in-exception-handlers). For the `ExternalWriteWithError`, you can add logic to the Exception Handler, such as logging the error or reverting the successful `ExternalWrite`.

If you don't use an Exception Handler, `LocalWrite` is rolled back automatically.

![Diagram showing an error in the last ExternalWrite in OutSystems Developer Cloud Studio.](images/last-externalwrite-odcs.png "Last ExternalWrite Error")

### Error in second `LocalWrite`

The first `LocalWrite` is successful, but the second `LocalWrite` fails. If an Exception Handler catches the exception, its **Abort Transaction** property sets what happens to the `LocalWrite`. For more information, refer to [Rollback in exception handlers](../transactions.md#rollback-in-exception-handlers).

If you don't use an Exception Handler, `LocalWrite` is rolled back automatically.

![Diagram showing a LocalWrite followed by an error during the second LocalWrite in OutSystems Developer Cloud Studio.](images/second-localwrite-odcs.png "Second LocalWrite Error")

### Error in last `LocalWrite`

The first `LocalWrite` and second `ExternalWrite` are successful, but the last node fails. ODC doesn't roll back the `ExternalWrite`. If an Exception Handler catches the exception, its **Abort Transaction** property sets what happens to the `LocalWrite`. For more information, refer to [Rollback in exception handlers](../transactions.md#rollback-in-exception-handlers).

If you don't use an Exception Handler, `LocalWrite` is rolled back automatically.

![Diagram showing an error in the last LocalWrite in OutSystems Developer Cloud Studio.](images/last-localwrite-error-odcs.png "Last LocalWrite Error")

## Correct logic output with external entities

ODC applies the transaction behavior for external entities and the OutSystems database. You decide whether the logic handles the failure scenarios of your requirements. The following checks are examples, not a complete list.

* The logic doesn't expect a rollback of an external write. Each request to an external entity commits or rolls back in its own transaction.
* The logic that writes to both the OutSystems database and external entities has an Exception Handler that catches the Database Exception, when a failure after an external write needs a response such as logging the error or reverting the external write.
* The Exception Handler's **Abort Transaction** property rolls back or keeps only the changes to the OutSystems database.
* Logic that calls a service action doesn't expect to roll back the service action after it ends successfully, because ODC has already committed the service action's transaction.
* A flow without an Exception Handler relies on ODC to roll back the OutSystems database writes of the main transaction when an exception isn't caught.

## Isolation level

The configuration of the external database sets its isolation level, and ODC keeps that setting. You can't change the isolation level at the connection or query level.

## Related resources

The following resource describes what the platform guarantees and what you check in a Mentor Studio proposal.

* For what the platform guarantees and what you validate, refer to [Platform guarantees and AI interpretation](../../../agentic-development/odc-ai-and-platform.md).
