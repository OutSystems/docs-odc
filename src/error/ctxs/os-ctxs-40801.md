---
summary: OS-CTXS-40801 occurs when a search or a file download in the OutSystems Developer Cloud (ODC) Context Service doesn't complete in time. Wait a few seconds and retry.
tags:
  - Agentic
  - AI
  - Troubleshooting
guid: 1814655d-c528-428c-a352-42f909a6ed39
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

# OS-CTXS-40801

## Error message

The message names the operation that timed out. Examples:

```
Search id SEARCH_ID not ready.
```

```
S3 read timed out.
```

`SEARCH_ID` is the identifier of the search request.

## Cause

An operation that the Context Service depends on didn't complete within its time budget. The cause depends on what sent the request:

* **Agent in an MCP host**: The search backend didn't respond within the retry budget. This can happen on the first query after an idle period while the search backend warms up.
* **Mentor chat history API**: Reading an attachment from storage timed out during a download.

## Impact

The request returned no results or no content.

## Recommended action

Wait a few seconds and send the same request again. If the issue continues after several minutes, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-CTXS-40801).
