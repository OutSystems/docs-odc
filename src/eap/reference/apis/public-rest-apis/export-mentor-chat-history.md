---
guid: 0904fc7b-87d1-4338-83c8-220a796bd0f0
locale: en-us
summary: Export the Mentor prompts of your ODC organization with an API. Run a full export, then incremental exports, for audits and archives.
figma:
coverage-type:
  - apply
  - unblock
topic:
  - export-mentor-chat-history
app_type: reactive web apps,mobile apps
platform-version: odc
content-type:
  - procedure
audience:
  - Platform administrator
  - Developer
tags:
  - Authentication
  - Authorization
  - Logging
  - Mentor
  - Pagination
  - REST
  - Web services
outsystems-tools:
  - odc portal
helpids:
isautopublish: true
---

# Export Mentor prompt history

To answer an audit or keep a record of AI-assisted development, export the prompts that developers in your organization submitted to Mentor. Use the Mentor chat history API for the export. The API lists the Mentor sessions of every developer in the organization. It returns the prompts of each session and downloads the files that developers attached to them. The API is read-only.

For what Mentor logs and who can read it, refer to [Prompt logging](../../../agentic-development/security-safeguards.md#prompt-logging).

## Prerequisites

Before you call the Mentor chat history API, make sure you have the following:

* An API client with the **Access chat history** permission, granted at the organization level. You grant the permission when you configure the permissions of the API client in ODC Portal. The API rejects a grant for specific portfolios with `OS-CTXS-50101`. For more information about API client permissions, refer to [Configure API access using an API client](authentication/create-api-client.md#edit-permissions-of-api-client).
* An access token from that API client. For more information, refer to [Get access token](authentication/get-access-token.md).

## Mentor chat history endpoints

The following table lists the endpoints of the Mentor chat history API. Every endpoint uses the `GET` method.

| Endpoint | Returns |
| --- | --- |
| `/api/context/v1/compliance/sessions` | The Mentor sessions of the organization. Each session includes the developer's `userId`, a `title`, a `status` of `active` or `archived`, and the `createdAt` and `updatedAt` times. |
| `/api/context/v1/compliance/sessions/{sessionId}/messages` | The prompts of a session, with the session details and the prompts in order. Each prompt lists the files the developer attached to it, with their IDs. |
| `/api/context/v1/compliance/sessions/{sessionId}/attachments/{attachmentId}/content` | A file that a developer attached to a prompt. |

A session that a developer archives stays in the results with the `archived` status. The attachment endpoint returns each file as a download, with the `Content-Disposition: attachment` header.

The sessions endpoint accepts the following query parameters:

* `userIds[]`: Returns only the sessions of the listed developers. Accepts up to 10 user IDs. Without this parameter, the endpoint returns the sessions of the whole organization.
* `orderBy`: Sorts the sessions by `createdAt`, the default, or by `updatedAt`.
* `createdAt.gte`, `createdAt.lte`, `updatedAt.gte`, and `updatedAt.lte`: Return only the sessions in a time range, in ISO 8601 format. Use the bounds that match the `orderBy` value. For example, `updatedAt.gte` requires `orderBy=updatedAt`.
* `limit`: Sets the number of sessions per page, from 1 to 500. The default is 100.

For the parameters and response schemas of every endpoint, refer to [Mentor chat history API](../mentor-chat-history-v1.md).

## Page through sessions and prompts

The sessions endpoint and the messages endpoint return results in pages. They use cursor pagination, which differs from the offset-limit pagination of other ODC REST APIs.

To get every page, follow these steps:

1. Send the first request without a `cursor` parameter.

1. Read `page.nextCursor` from the response. Send the same request again with `cursor=NEXT_CURSOR`, keeping the same `orderBy` value and filters.

    Replace `NEXT_CURSOR` with the value of `page.nextCursor`.

1. Repeat until the response has no `page.nextCursor`.

The messages endpoint returns up to 50 prompts per page by default. Set `limit` to a value from 1 to 100 to change the page size.

## Export the prompt history of your organization

An export starts with a full export, which reads every session once. Later incremental exports read only the sessions that changed since the previous export. A session changes when a developer adds a prompt to it or archives it.

To export the Mentor prompt history of your organization, follow these steps:

1. Record the current time as your checkpoint.

1. Run the full export. List every session ordered by creation time:

    `GET /api/context/v1/compliance/sessions?orderBy=createdAt`

    For each session, read its prompts with the messages endpoint. Download the attachments listed on each prompt.

1. For each incremental export, record the current time as the next checkpoint. Then list the sessions that changed since the previous checkpoint:

    `GET /api/context/v1/compliance/sessions?orderBy=updatedAt&updatedAt.gte=CHECKPOINT`

    Replace `CHECKPOINT` with the checkpoint time of the previous export, in ISO 8601 format.

    For each session in the results, read its prompts again and download any attachments that your archive doesn't have. The results include sessions that a developer created, continued, or archived after the checkpoint.

To stay within the rate limit, spread the requests of an export over time. All the endpoints of the Mentor chat history API share one limit per organization, file downloads included. When your organization exceeds the limit, the API returns `429` with `OS-CTXS-42901`. For more information, refer to [Rate limits for the APIs](rate-limiting.md).

## Audit of Mentor prompt history access {#audit-of-mentor-chat-history-access}

ODC records access to developers' Mentor prompts in the audit trail of your organization. The audit trail records the following operations, with the identity of the caller:

* `ReadMentorTranscript`: A request read the prompts of a session.
* `DownloadMentorAttachment`: A request downloaded an attachment.

The audit trail also records a failed or denied attempt to read the prompts of a session or download an attachment. A request that lists sessions returns no prompts or files, and the audit trail doesn't record it.

ODC writes the audit record before the API returns any content. If ODC can't write the record, the API returns no content and responds with `OS-CTXS-50003`.

To find the records, open **ODC Portal** > **Management** > **Admin** > **Audit trail** and search for the full operation name, for example `ReadMentorTranscript`. For more information, refer to [Audit trail](../../../monitor-and-troubleshoot/audit-trail/audit-trail.md).

## Errors from the Mentor chat history API

When a request fails, the response body carries an `OS-CTXS` code in its `errorCode` field. The following table lists the codes that are specific to an export and links to the page that describes each fix.

| HTTP status | Code | Cause |
| --- | --- | --- |
| `401` | [OS-CTXS-40101](../../../../error/ctxs/os-ctxs-40101.md) | The request has no valid access token. |
| `403` | [OS-CTXS-40304](../../../../error/ctxs/os-ctxs-40304.md) | The caller doesn't hold the **Access chat history** permission. |
| `404` | [OS-CTXS-40401](../../../../error/ctxs/os-ctxs-40401.md) | The session or attachment doesn't exist in the organization. |
| `429` | [OS-CTXS-42901](../../../../error/ctxs/os-ctxs-42901.md) | The organization exceeded the rate limit. |
| `500` | [OS-CTXS-50003](../../../../error/ctxs/os-ctxs-50003.md) | ODC couldn't write the audit record, so the API returned no content. |
| `501` | [OS-CTXS-50101](../../../../error/ctxs/os-ctxs-50101.md) | The permission applies to specific portfolios instead of the organization. |

For the other codes, refer to [Context Service errors](../../../../error/ctxs/context-service-errors.md).
