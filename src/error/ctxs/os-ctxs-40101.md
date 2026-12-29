---
summary: OS-CTXS-40101 occurs when the OutSystems Developer Cloud (ODC) Mentor chat history API can't establish who sent a request. Check the access token and the tenant header.
tags:
  - Authentication
  - Authorization
  - Mentor
  - Multi-Tenant
  - Troubleshooting
  - Web services
guid: 2ff17285-5897-433a-a769-1d15d07a2e40
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
audience:
  - Developer
  - Platform administrator
outsystems-tools:
  - none
coverage-type:
  - unblock
topic:
  - context-service-errors
isautopublish: true
---

# OS-CTXS-40101

## Error message

```
Caller identity could not be established.
```

## Cause

The Mentor chat history API couldn't establish who sent the request. One of the following applies:

* The request has no `Authorization` header.
* The header doesn't carry a valid bearer access token.
* The token doesn't identify a caller.
* The tenant in the token doesn't match the `X-OSTenant` header.

## Impact

The API rejected the request without processing it. The audit trail has no record of the request, because the API identified no caller to record.

## Recommended action

Get a new access token for your API client and send it in the `Authorization` header as `Bearer ACCESS_TOKEN`. Replace `ACCESS_TOKEN` with the access token. Set the `X-OSTenant` header to the ID of the tenant that issued the token. If the error continues with a valid token, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-CTXS-40101) and include the error code.
