---
summary: OS-CTXS-40304 occurs when the caller of the OutSystems Developer Cloud (ODC) Mentor chat history API doesn't hold the Access chat history permission. Ask an administrator to grant it.
tags:
  - Authorization
  - Mentor
  - Troubleshooting
guid: d98ba267-735e-44bd-bef2-dfee9bf23f26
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

# OS-CTXS-40304

## Error message

```
Caller lacks the Access chat history permission.
```

## Cause

The user or API client that sent the request doesn't hold the **Access chat history** permission. The Mentor chat history API requires this permission on every endpoint.

## Impact

The API rejected the request and returned no data. When the refused request reads the prompts of a session or downloads a file, the audit trail records it as a denied attempt. A refused session listing isn't recorded.

## Recommended action

Ask an organization administrator to grant the **Access chat history** permission to your user or API client at the organization level. Then retry the request. If you already hold the permission, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-CTXS-40304) and include the error code.
