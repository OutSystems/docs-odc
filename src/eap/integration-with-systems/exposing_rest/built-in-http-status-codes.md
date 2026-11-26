---
summary: "ODC REST API built-in HTTP status codes reference: 200, 400, 401, 403, 404, 405, 406, 415, and 500 with causes and how to set custom codes."
tags:
  - Authentication
  - REST
  - Web services
locale: en-us
guid: dcb96e66-c362-42fd-a2b2-42515c06c07b
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
coverage-type:
  - remember
topic:
  - rest-api-customization
isautopublish: true
---

# Built-in HTTP status codes

OutSystems uses the following HTTP status codes when working with exposed REST API methods:

| Status Code | Reason Phrase | Description |
| --- | --- | --- |
| 200 | OK | Success. |
| 400 | Bad Request | Problem with the request. The response body lists the errors. |
| 401 | Unauthorized | Missing Authorization header when the method uses Basic authentication. |
| 403 | Forbidden | The service requires SSL or allows access only according to the Internal Network environment setting. |
| 404 | Not Found | The specified REST API or method doesn't exist. |
| 405 | Method Not Allowed | The REST API Method is not allowed to be used with the specified HTTP method (e.g. you are calling the REST API method with a PUT request instead of POST). |
| 406 | Not Acceptable | The 'Accept' header of the request requires a response media type that is not supported. |
| 415 | Unsupported Media Type | The method expects a different 'Content-Type' header value in the request. |
| 500 | Internal Server Error | Any unhandled exception that appears in the application logic. The response body lists the errors. |

For more information about the format of the error response body, refer to [Error response body](throw-a-custom-error-in-an-exposed-rest-api.md#error-response-body).

You can use the [Response_SetStatusCode](../../reference/libraries/http.md#response_setstatuscode) action of the HTTP library to set a custom status code. Please note that this is an advanced extensibility scenario, so be sure to test if it works as intended in your specific infrastructure.
