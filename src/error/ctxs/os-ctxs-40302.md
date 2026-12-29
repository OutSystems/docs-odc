---
summary: OS-CTXS-40302 occurs when an upstream authorization check denies a request to the OutSystems Developer Cloud (ODC) Context Service. Contact Support.
tags:
  - Authentication
  - Authorization
  - Mentor
  - Troubleshooting
guid: 619ff696-e37a-47fd-b359-99b94efcdb31
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
audience:
  - Developer
outsystems-tools:
  - none
coverage-type:
  - unblock
topic:
  - context-service-errors
isautopublish: true
---

# OS-CTXS-40302

## Error message

```
Claims Agent Service denied access.
```

## Cause

An upstream authorization check denied access for the current request. The meaning depends on what sent the request:

* **Agent in an MCP host**: The denial is a service-level decision, not a user-level permission check.
* **Mentor chat history API**: The authorization service rejected the access token that the request carried.

## Impact

The Context Service rejected the request without processing it.

## Recommended action

The action depends on what sent the request:

* **Agent in an MCP host**: Create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-CTXS-40302) and include the error code.
* **Mentor chat history API**: Get a new access token for your API client and retry. If the error continues, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-CTXS-40302) and include the error code.
