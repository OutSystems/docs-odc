---
summary: OS-CTXS-40401 occurs when the OutSystems Developer Cloud (ODC) Context Service can't find a resource that matches the request. Verify the identifier and retry.
tags:
  - Troubleshooting
guid: c39d9ba8-a237-4ca0-b25b-1c8000600798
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
isautopublish: true
topic:
  - context-service-errors
---

# OS-CTXS-40401

## Error message

```
Resource not found.
```

## Cause

The Context Service couldn't find a resource that matches the request. The reason depends on what sent the request:

* **Agent in an MCP host**: Common reasons are a stale or incorrect identifier, a resource that lives in a different stage, or a resource that no longer exists.
* **Mentor chat history API**: The session or attachment ID doesn't exist in your tenant, or the attachment doesn't belong to the session in the request path.

## Impact

The Context Service returned no data for the request.

## Recommended action

The action depends on what sent the request:

* **Agent in an MCP host**: Verify the resource identifier in your prompt. Confirm the resource exists in the stage you're targeting.
* **Mentor chat history API**: Compare the IDs in the request path with the IDs in the session list and the session's prompts.

If the identifier is correct and the resource exists, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-CTXS-40401).
