---
summary: OS-CTXS-50101 occurs when the Access chat history permission has a scope that the OutSystems Developer Cloud (ODC) Mentor chat history API doesn't support. Grant it at the organization level.
tags:
  - Authorization
  - Mentor
  - Troubleshooting
guid: 583a2845-684f-4a33-85fb-390d03933ec1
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

# OS-CTXS-50101

## Error message

```
The granted permission scope cannot be served by this service.
```

## Cause

The caller holds the **Access chat history** permission only for specific portfolios. The Mentor chat history API accepts the permission only when it applies to the whole organization.

## Impact

The API rejected the request and returned no data.

## Recommended action

Ask an organization administrator to grant the **Access chat history** permission at the organization level, then retry the request. If the permission already applies to the organization, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-CTXS-50101) and include the error code.
