---
summary: Unused action in OutSystems Developer Cloud (ODC) apps or libraries increases code size and security risks. Delete it if not needed.
tags:
  - Libraries
  - Logic
  - Optimization
  - Refactoring
  - Security
  - Technical Debt
  - Troubleshooting
guid: 395ec5da-9a47-4849-9a22-cbaffa541e8e
locale: en-us
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
coverage-type:
  - unblock
  - remember
audience:
  - Developer
  - Front-end developer
  - Architect
  - Tech lead
outsystems-tools:
  - odc studio
  - odc portal
topic:
  - remove-unused-action
isautopublish: true
---
# Unused action in app or library

An action that isn't used in an app or library and isn't exposed to other apps or libraries because its **Shareable** property is set to **No**.

## Impact

Unused actions can enlarge your code, make maintenance difficult, and increase security risks.

## Why is this happening?

The app or library does not utilize the defined action anywhere.

## How to fix

Consider deleting the action if it isn't strictly necessary.
