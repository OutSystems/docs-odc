---
summary: OutSystems Developer Cloud (ODC) Mentor chat history API v1 reference for listing the Mentor sessions of an organization, reading their prompts, and downloading the files attached to them.
locale: en-us
guid: 64b00c66-eea9-4f40-a385-dc04e4d14458
app_type: mobile apps, reactive web apps
platform-version: odc
content-type:
  - reference
audience:
  - Platform administrator
  - Developer
coverage-type:
  - remember
topic:
  - export-mentor-chat-history
figma:
api-render: true
tags:
  - Logging
  - Mentor
  - REST
  - Web services
outsystems-tools:
  - odc portal
isautopublish: true
---

# Mentor chat history API

Use the Mentor chat history API to retrieve the prompts that developers in your organization submitted to Mentor, for audits and archives. The API lists the Mentor sessions of every developer in the organization. It returns the prompts of each session and downloads the files that developers attached to them. The API is read-only.

To call the API, use an API client with the **Access chat history** permission. Grant the permission at the organization level. For the steps of a full export and an incremental export, refer to [Export Mentor prompt history](public-rest-apis/export-mentor-chat-history.md).

## Endpoint reference

The following reference lists the endpoints of the Mentor chat history API, with the parameters and responses of each endpoint.

<style>
#b3-b4-b1-InjectHTMLWrapper {height: auto!important}
.image-zoom div div{height: auto!important}
rapi-doc::part(section-overview-title) {display: none}
</style>

<rapi-doc spec-url = 'resources/mentor-chat-history-api-v1.json'  theme = 'light' nav-bg-color = '#fff' show-header = 'false'  show-info = 'true'  allow-authentication ='false'  allow-server-selection = 'true' default-api-server = 'https://{odc-portal-domain}/api/context/v1'  allow-api-list-style-selection ='false' render-style = 'view' layout = 'column' show-method-in-nav-bar = 'as-plain-text' use-path-in-nav-bar = 'true' allow-spec-file-download = 'true' show-side-nav = 'true' allow-try='false' regular-font = 'NotoSans' primary-color = '#242320' bg-color = '#fff' text-color = '#4D4D49' mono-font = 'monospace' allow-schema-description-expand-toggle = 'false' schema-style = 'tree' schema-description-expanded = 'true' default-schema-tab = 'schema'>
</rapi-doc>

