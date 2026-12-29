---
summary: OS-CTXS-42901 occurs when your tenant sends more requests to the OutSystems Developer Cloud (ODC) Context Service than the rate limit allows. Wait and retry.
tags:
  - Multi-Tenant
  - REST
  - Troubleshooting
guid: 92782d26-7c2c-4bba-a312-96d026d340b5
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

# OS-CTXS-42901

## Error message

```
Rate limit exceeded for this tenant. Maximum LIMIT requests per minute.
```

`LIMIT` is the number of requests your tenant can send per minute to the API that returned the error.

## Cause

Your tenant sent more requests than the rate limit allows in the current one-minute window. The limit applies per tenant, so requests from every user and API client in your organization count toward it. The Mentor chat history API has its own limit, shared by all its endpoints, file downloads included.

## Impact

The API rejected the request without processing it. The response carries a `Retry-After` header with the number of seconds to wait, and the `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`, and `RateLimit-Policy` headers.

## Recommended action

Wait the number of seconds in the `Retry-After` header, then retry the request. If the response has no `Retry-After` header, wait 60 seconds. For exports, space out requests so that a run stays under the limit. For the limits of each API, refer to [Rate limits for the APIs](../../eap/reference/apis/public-rest-apis/rate-limiting.md).
