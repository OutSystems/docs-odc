---
summary: "OutSystems Developer Cloud (ODC) REST API custom error: use a User Exception and Raise Error element to return a custom HTTP status code."
tags:
  - REST
  - Web services
locale: en-us
guid: e1d028a0-d688-4cbb-93c1-caecb302ee9a
app_type: mobile apps, reactive web apps
figma: https://www.figma.com/file/6G4tyYswfWPn5uJPDlBpvp/Building-apps?type=design&node-id=3213%3A21311&t=ZwHw8hXeFhwYsO5V-1
platform-version: odc
audience:
  - Developer
outsystems-tools:
  - odc studio
coverage-type:
  - apply
topic:
  - custom-rest-errors
isautopublish: true
---

# Throw a custom error in an exposed REST API

When a REST API method runs into an error, it's useful to send a meaningful error message to the client about what happened. Some problems are automatically handled by OutSystems, but you have the possibility to add custom error handling to your logic.

## Built-in error handling

When OutSystems receives a REST API request, it checks if the request is valid. If the **request isn't valid**, OutSystems does the following:

1. Sets the [HTTP status code of the response](built-in-http-status-codes.md) according to the type of the issue.
1. Adds an error message to the response body for each issue detected in the validation step.
1. Sends the response immediately to the caller, without running the action flow defined for that request.

If the REST API request is valid, OutSystems starts running the action flow of the REST API method. An **unhandled exception** can occur in the REST API method or in a callback such as OnRequest, OnAuthentication, or OnResponse. The built-in error handler catches the exception and does the following:

1. Rolls back the changes to the OutSystems database that the request hasn't committed. Changes that the logic committed with **CommitTransaction**, writes to external entities, and changes that service actions committed stay in place.
1. Sets the HTTP status code of the response to 500 Internal Server Error. If your logic set a different error status code before the exception occurred, OutSystems keeps that status code.
1. Adds the error message of the exception to the response body.
1. Sends the response to the caller.

### Error response body {#error-response-body}

When the request isn't valid or an unhandled exception occurs, the body of the error response is a JSON object in the problem details format defined in RFC 9457. The object has the following properties:

* `type`: A link to the definition of the HTTP status code.
* `title`: A short description of the error.
* `status`: The HTTP status code of the response.
* `errors`: An object that groups the error messages. Each property of this object holds a list of messages. The property name depends on where OutSystems detected the error. For example, parameter validation errors are under `ValidationErrors` and exception messages are under `Error`. To get all the messages, read every property of the object.
* `traceId`: An identifier of the request.

The following is an example of the response body for a request that's missing a mandatory URL parameter and the request body:

```javascript
{
    "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
    "title": "One or more validation errors occurred.",
    "status": 400,
    "errors": {
        "ValidationErrors": [
            "The 'Id' URL parameter is missing in the request.",
            "The request body is missing."
        ]
    },
    "traceId": "00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01"
}
```

## Throw a custom error

When developing your exposed REST API you may need to throw your own custom errors, different from the [built-in errors](built-in-http-status-codes.md).

To throw a custom error in your REST API, do the following:

1. Create a User Exception for the custom error you want to throw.  

    ![Screenshot of the process to add a custom error by creating a User Exception in OutSystems](images/custom-error-user-exception-odcs.png "Creating a User Exception for Custom Error")

1. Go to the flow of the REST API method or the callback (such as OnAuthentication or OnRequest) where you want to throw the error and add a Raise Error element.

1. Set the Exception property to the User Exception you have created.

1. Set the Exception Message property to your custom error message.

1. If you want to send a custom error code, [set the HTTP Status Code of the response](change-the-http-status-code-of-a-rest-api.md) with your custom value. Otherwise, OutSystems returns an HTTP 500 status code.

    ![Screenshot showing how to set the Exception properties and HTTP Status Code for a custom error in OutSystems](images/custom-error-raise-error-flow-odcs.png "Exception Properties and HTTP Status Code")
