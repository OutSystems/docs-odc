---
guid: f22a3000-8737-4436-a0ba-85eb760da80c
locale: en-us
summary: OutSystems Developer Cloud (ODC) Code Quality flags client logic that reaches a sensitive system action, such as a role grant or a password reset, through a server action.
figma:
coverage-type:
  - unblock
  - remember
topic:
  - protect-access-control
app_type: reactive web apps,mobile apps
platform-version: odc
audience:
  - Developer
  - Front-end developer
tags:
  - Authentication
  - Authorization
  - Logic
  - Roles
  - Security
  - Technical Debt
outsystems-tools:
  - odc portal
helpids:
isautopublish: true
---

# Sensitive system action reachable from client logic

This finding flags client logic that calls a server action that runs a sensitive system action, directly or through other server actions. Every server action that client logic calls is an HTTP endpoint. Anyone who calls the endpoint can set the inputs of the sensitive action.

Code Quality treats the following actions as sensitive, where `ROLENAME` is the name of an app role and `TIMERNAME` is the name of a timer:

* `Grant<ROLENAME>Role` and `Revoke<ROLENAME>Role`
* [StartResetPassword, StartUpdateEmail, and StartUserRegistration](../../../reference/system-actions/user.md)
* [ApplicationInvalidateCache](../../../reference/system-actions/application-invalidate-cache.md)
* [HumanActivityAssign, HumanActivityOpen, HumanActivityRelease, and ProcessTerminate](../../../reference/system-actions/workflows.md)
* `Wake<TIMERNAME>`

<div class="info" markdown="1">

A call that passes `GetUserId()` from the client as a parameter appears as an [Insecure usage of GetUserId function on client context](insecure-usage-of-getuserid-on-client-context.md) finding instead.

</div>

## Impact {#impact}

A malicious user, even an authenticated one, can call the server action directly and change its parameters. For example, the user can do the following:

* Grant themselves a role.
* Get the verification code of another user's password reset.
* Invalidate the cache repeatedly and slow down the app.

## Why is this happening? {#why-happening}

A client action or screen action calls a server action that runs one of the sensitive actions. The sensitive action runs in that server action or in a server action that it calls, up to five levels deep.

## How to fix {#how-fix}

To prevent client input from reaching the sensitive action, do the following:

* Run sensitive system actions only from server logic that the client doesn't call with arbitrary parameters, such as a timer.
* If the client must trigger the operation, check the user's permissions on the server with `Check<ROLENAME>Role()` and `GetUserId()` before the sensitive action.
* Treat every input that comes from the client as untrusted, including user and record identifiers.
* Send verification codes to the user by email from the server instead of returning them to the client.

For more information, refer to [Validate user permissions on server-side logic](../../../building-apps/logic/best-practices-logic.md#validate-permissions-server-side).
