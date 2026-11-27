---
summary: Explore how to handle and manipulate REST API errors in OutSystems Developer Cloud (ODC) by using exception handlers and the OnAfterResponse callback.
tags:
  - Logging
  - REST
  - Troubleshooting
  - Web services
locale: en-us
guid: 7cec44e7-afba-470f-ae17-1804d2b0ae4d
app_type: mobile apps, reactive web apps
figma: https://www.figma.com/file/6G4tyYswfWPn5uJPDlBpvp/Building-apps?type=design&node-id=3213%3A21333&t=ZwHw8hXeFhwYsO5V-1
platform-version: odc
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
coverage-type:
  - apply
  - unblock
topic:
  - customize-rest-callbacks
  - handle-rest-status-codes
  - handle-webservice-errors
isautopublish: true
---

# Handling REST errors

A web service error, including a REST error, occurs when there is a problem with the communication between a client and a web service. Web services allow different apps to communicate with each other over the internet or a network. When something goes wrong during this communication, an error occurs.

Web service errors typically manifest as HTTP status codes, with codes in the 4xx range indicating client errors (for example, 404 Not Found, 400 Bad Request) and codes in the 5xx range indicating server errors (for example, 500 Internal Server Error). If not handled correctly, these errors can disrupt the normal flow of your app, leading to a poor user experience.

Handling web service errors is critical to developing robust and reliable apps. When interacting with web services, various issues can arise, such as network failures, server errors, or bad responses. Properly managing these errors ensures that your app can handle unexpected situations and provide meaningful feedback to users. To effectively manage web service errors, you can implement error-handling mechanisms such as try-catch blocks, custom error messages, and logging. Additionally, it's essential to differentiate between recoverable and non-recoverable errors. Recoverable errors, such as temporary network issues, your app can retry, while non-recoverable errors, like wrong API keys, require your intervention.

When you consume a REST API method, OutSystems throws an exception in the following cases:

* The service returns an HTTP error status code, 400 or above.
* The service returns a redirect status code, from 300 to 399. OutSystems doesn't follow redirects. The request doesn't reach the address in the **Location** header.

To handle these responses with your own logic, catch the exception in an Exception Handler.

Handling webservice errors is crucial for ensuring a good user experience. When a webservice error occurs, follow these steps to manage the error and provide feedback to the end user:

1. **Detect the Error**: When a webservice call fails, capture the error status code and message. This can be done using exception handling mechanisms provided by ODC.

1. **Log the Error**: Record the error details in your logging system. This helps in diagnosing issues later and understanding the frequency and nature of errors.

1. **User Notification**: Inform the user about the error in a user-friendly manner. Avoid technical jargon and provide a clear message that explains the issue and any steps the user can take to resolve it.

1. **Retry Logic**: Implement a retry mechanism for transient errors. Sometimes, errors occur due to temporary issues like network instability. Retrying the request a few times can resolve the issue without user intervention.

1. **Fallback Mechanism**: Provide an alternative solution or a fallback mechanism if the webservice error persists. This could be displaying cached data or offering an offline mode.

## Catching and handling REST API exceptions

To handle a REST API error in ODC, you can do the following:

1. Add an Exception Handler to the logic that uses the REST API method, and set the **Exception** property to `All Exceptions` so that the exception handler catches all exceptions.

    ![Exception Handler flow for handling all exceptions](images/flow-allexceptions-ss.png "Exception Handler flow for handling all exceptions")

1. Implement the logic in the exception handler flow to handle the error, like displaying a message to the end user and logging the error.

## Manipulating received error responses

In certain situations, you might want to manipulate a REST error response at a lower level before OutSystems throws an exception.

You can do this by using the OnAfterResponse callback. These actions run before OutSystems processes the REST response, and you can use them to manipulate the response headers, body, and status code.

For example, you might want to:

* Throw specific User Exceptions based on the received error.

    ![Example of throwing a specific User Exception in an action flow](images/rest-handle-errors-ss.png "Example of throwing a specific User Exception in an action flow")

* Change the status code of a REST error response to 200 (success) so that OutSystems doesn't raise an exception in a specific case.

## Fix redirect errors from a consumed REST API

When the service at the configured URL returns a 3xx status code, the consumed REST API method fails with an exception that reports a redirect response. If the response has a **Location** header, the exception message includes the redirect target. Common causes are a base URL that uses `http://` for a service that redirects to `https://`, and an endpoint that moved to another address.

To fix the error, set the base URL of the consumed REST API to the address that the service redirects to. You can change the base URL for each stage in ODC Portal. For more information, refer to [Configure API base URL and basic authentication](consume-a-rest-api.md#configure-api-base-url-and-basic-authentication).

If the service returns redirects as part of its normal responses, handle them in the OnAfterResponse callback. The callback runs before OutSystems checks the status code. To prevent the exception, set **StatusCode** to a value from 200 to 299 in the callback. OutSystems then reads the response body into the method output. If the body doesn't match the output, for example an HTML redirect page, set **ResponseText** to an empty value or to a value that matches the output structure. To get the redirect target, read the **Location** header from **Headers**.
