---
summary: OS-CTXS-50003 occurs when the OutSystems Developer Cloud (ODC) Mentor chat history API can't record a request in the audit trail, so it doesn't perform the request. Wait and retry.
tags:
  - Logging
  - Mentor
  - Security
  - Troubleshooting
guid: f0ca6faf-97ad-454e-bd02-b73f62ef61eb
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

# OS-CTXS-50003

## Error message

```
The operation was not performed because it could not be recorded in the audit trail.
```

## Cause

The Mentor chat history API records every read of a session's prompts and every file download in your organization's audit trail before it returns any content. The API couldn't write that record, so it rejected the request.

## Impact

The API returned no content, because it returns prompts and files only after it records the request in the audit trail.

## Recommended action

Wait a few minutes and try again. If the issue continues, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-CTXS-50003) and include the error code.
