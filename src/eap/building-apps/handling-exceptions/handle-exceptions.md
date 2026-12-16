---
summary: Exception handling in OutSystems Developer Cloud (ODC) covers exception types (User, Database, Security, Communication), hierarchy, messages, logging, and the Abort Transaction property of Exception Handlers.
tags:
  - Authentication
  - Authorization
  - Data Integrity
  - Logging
  - Logic
  - Security
locale: en-us
guid: ec639f37-b5ee-4ca4-974d-9096596614ae
app_type: mobile apps, reactive web apps
figma: https://www.figma.com/file/6G4tyYswfWPn5uJPDlBpvp/Building-apps?type=design&node-id=3213%3A21345&t=ZwHw8hXeFhwYsO5V-1
platform-version: odc
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
coverage-type:
  - understand
topic:
  - exception-handling
  - raise-exception
isautopublish: true
---

# Handling exceptions

An exception is an exceptional circumstance that prevents your application flow from running normally. For example, when your application fetches data from an external system, and that system is experiencing a downtime.

Raise exceptions only for exceptional circumstances, and use regular logic to control the flow of your app.

When an exception is raised, the execution of the application flow is interrupted.

In OutSystems you can handle exceptions in your application using the Exception Handler action flow element. For raising exceptions in your logic, use the Raise Exception action flow element.

## Types of Exceptions { #types }

There are several types of exceptions, which differ in the way they are raised and how they can be handled in the application. Exceptions follow a hierarchy that determines how they are handled:

![Diagram showing the hierarchy of exception types in OutSystems, including All Exceptions, User Exception, Database Exception, and Security Exception](images/exception-types-diag.png "Exception Types Hierarchy in OutSystems")

In this hierarchy, a "parent node" exception can handle any "children node" exception type. However, if both a child and parent node are available, the exception handler selects the child node because it is more specific to the error. For example, if there is no Invalid Login Exception handler but a Security Exception handler exists, the Security Exception handler handles the login error. However, if both are present, the InvalidLoginException handler handles the login error.

In OutSystems you have the following types of exceptions:

### All Exceptions

All Exceptions is the most general exception, including all the remaining. This means that an Exception Handler for All Exceptions handles an exception of any type if there is not a more specific Exception Handler to handle it.

You can use All Exceptions if, within that specific scope, you want to handle all the exceptions in the same way.

### User Exception { #user-exception }

You can create your own User Exceptions and raise them in your logic in specific conditions. For example, create a User Exception named UnavailableExternalSystem, and raise it in your logic when the external system that your app fetches data from is unavailable.

The User Exceptions that you create are "children nodes" of the general User Exception. A general User Exception Handler handles any of your own User Exceptions if it appears in the flow before an Exception Handler for your specific User Exception.

A User Exception raised by a service action arrives in the consumer app as the general User Exception. For more information, refer to [Exceptions in service actions](../../app-architecture/service-actions.md#exceptions-in-service-actions).

### Database Exception { #database-exception }

Database Exceptions are raised by OutSystems when there is an error related to the database management system, such as:

* Violation of a database constraint due to the creation of a record that already exists or duplication information in a unique index
* Creating or updating data in some entity with the incorrect data type
* Attempts to violate a Delete Rule relationship set as Protect

OutSystems can raise Database Exceptions whenever you are interacting with the database engine, such as, when using an aggregate, an SQL query or an entity action.

### Security Exception { #security-exception }

OutSystems can raise Security Exceptions whenever you have authentication or other security mechanisms in your application. Security Exceptions include:

Invalid Login
:   Occurs when it is not possible to validate the login credentials provided by the end-user. It can occur in situations such as missing or wrong identity provider configurations, or the communication with the identity provider has failed.

Not Registered
:   The end-user is not registered and cannot access the current screen without registration. When you create new custom Roles in your app, OutSystems creates specific Role Exceptions under Not Registered Exception:

    * Not &lt;Role&gt;: The end-user accesses a screen without an authorized Role.

OutSystems allows you to raise in your logic the Not Registered Exception or any of the existing Role Exceptions.

A Security Exception Handler handles any of the above exceptions if there isn't a more specific Exception Handler. Handle Security Exceptions in the **OnException** actions of your UI Flows.

### Communication Exception

ODC raises a Communication Exception when a call from the client device to the server, or from an app to a service action, fails because of a communication problem. For example, the client device has no internet connection. A call from the client device also raises a Communication Exception when the server doesn't reply within the timeout. You set the default timeout in the **Default Timeout in seconds** property of the app. To override it for a call, use the **Server Request Timeout** property of the action or aggregate.

An app that calls a service action also raises a Communication Exception when the producer app is unreachable or doesn't have the service action. The producer app is the app that exposes the service action. A call to a service action that doesn't get a response within 100 seconds doesn't raise a Communication Exception. It raises an exception that only an **All Exceptions** handler catches. For more information, refer to [Exceptions in service actions](../../app-architecture/service-actions.md#exceptions-in-service-actions).

Only ODC raises Communication Exceptions. You can't raise them in your logic.

## Exception message

When OutSystems raises an exception, the **ExceptionMessage** property of the Exception Handler element is automatically filled in with a problem description. When you raise an exception in your logic, such as a User Exception, you must define the message in the **Exception Message** property of the Raise Exception element.

## Exception handlers and database transactions

When an Exception Handler in server-side logic catches an exception, its **Abort Transaction** property sets whether ODC rolls back the changes to the OutSystems database that the request hasn't committed. The default value, **Yes**, rolls back the changes. With **No**, the handler keeps the changes, and ODC commits them when the request ends without another exception. Writes to external entities and calls to service actions run in their own transactions, and the property doesn't roll them back.

For more information, refer to [Rollback in exception handlers](../data/transactions.md#rollback-in-exception-handlers).

## Exception logs { #exception-logs }

When an Exception Handler catches an exception, its **Log Error** property sets whether ODC logs the exception. You can check logged exceptions in ODC Portal.

ODC logs some exceptions whatever the value of **Log Error**:

* **Exceptions that reach client logic**: A server action that client logic calls, or a data action or aggregate that a screen or block fetches, ends with an exception that no server-side Exception Handler catches. The server logs the exception before it returns it to the client. The **Log Error** property of the client-side handler doesn't change that log entry.

* **Exceptions from service actions**: When a service action ends with an exception that it doesn't catch, the producer app logs the exception. If the handler in the consumer app has **Log Error** set to **Yes**, the consumer app logs the exception too.

* **Exceptions from integrations**: ODC logs every exception that an integration raises.

* **Unhandled exceptions in server-side logic**: ODC logs every exception in server-side logic that no Exception Handler catches.

You can report an expected condition, such as a failed validation, from a server action to the screen without an error log entry. To do so, catch the exception in the server action and return the result in output parameters.
