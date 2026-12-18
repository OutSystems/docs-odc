---
guid: 76ea1e66-9540-494d-a794-93d868da4852
locale: en-us
summary: OutSystems Developer Cloud (ODC) Code Quality flags server calls behind a client-side role check when the server logic doesn't check the same role.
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
  - Authorization
  - Logic
  - Roles
  - Screens
  - Security
  - Technical Debt
outsystems-tools:
  - odc portal
helpids:
isautopublish: true
---

# Role-specific data or actions not protected on the server

This finding flags a server call on a screen that shows or enables content only for some roles, using a `Check<ROLENAME>Role()` call on the client. Code Quality reports the finding when the server logic behind that call doesn't check the same role. The server call is a screen aggregate that runs on the server, a data action, or a server action that a screen action calls. Replace `ROLENAME` with the name of the role.

## Impact {#impact}

Client-side role checks only hide content in the UI. The server calls behind the screen are still HTTP endpoints. Any logged-in user, whatever their role, can do the following:

* See the server requests in their browser's developer tools.
* Call the endpoints directly using any HTTP client.
* Get the data or run the actions that the UI hides from them.

## Why is this happening? {#why-happening}

The screen checks a role on the client and calls server logic that doesn't check that role. The client check is in an If or Switch condition, or in a widget property such as **Visible**.

Code Quality checks the server logic behind the call for the same role check, including server actions nested up to five levels deep. Code Quality accepts the following checks:

* An If or Switch condition with `Check<ROLENAME>Role()` in the server action or data action
* A filter with `Check<ROLENAME>Role()` in the aggregate

Code Quality doesn't accept a server check of a different role. For example, Code Quality flags a screen that checks `CheckManagerRole()` on the client and calls a server action that only checks `CheckAuditorRole()`.

## How to fix {#how-fix}

To protect the data and actions behind the screen, do the following:

* Add the same `Check<ROLENAME>Role()` validation to the server logic, in the server action or the data action, or as a filter in the aggregate.
* Get the user identifier with `GetUserId()` on the server instead of receiving it from the client.
* Keep the client-side check to adapt the UI, and enforce access control on the server.
* If several roles need different data, split the logic into separate server actions, each one checking its own role.

For more information, refer to [Validate user permissions on server-side logic](../../../building-apps/logic/best-practices-logic.md#validate-permissions-server-side) and [Control access in your app with end-user roles](../../../user-management/secure-app-with-roles.md#control-access-in-your-app-with-end-user-roles).
