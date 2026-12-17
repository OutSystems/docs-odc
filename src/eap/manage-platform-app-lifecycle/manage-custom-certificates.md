---
summary: Add, rename, renew, and delete the custom certificates of a stage in ODC Portal, and resolve upload errors.
helpids: 30792, 30793
tags:
  - Infrastructure
  - Security
  - Troubleshooting
guid: fe2dfd71-1a49-469c-a4de-cdbf0a7b29bb
locale: en-us
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/design/la33iciyGndnV5JRqR359g/Managing-OutSystems-platform-and-apps?node-id=5265-10
audience:
  - Platform administrator
outsystems-tools:
  - odc portal
content-type:
  - procedure
  - reference
coverage-type:
  - remember
  - apply
  - unblock
topic:
  - certificate-expiry-status
  - custom-certificate-admin
  - custom-certificate-files
isautopublish: true
---

# Manage custom certificates in ODC Portal

To let the apps in a stage trust external systems you need to add custom certificates for the target stage in ODC Portal. You manage them in **Management** > **Secure** > **Certificates**. For more information, refer to [Custom certificates in ODC](custom-certificates.md).

## Prerequisites

Before you are able to manage certificates, make sure you have the following:

* The Manage certificates permission for the stage. With only the View configurations permission, you can view certificates but not change them. For more information about permissions, refer to [Roles and permissions for members (IT-users)](../user-management/roles.md#permissions-registry).
* For a new certificate, a PEM file that meets the requirements and limits in [Certificate to upload](custom-certificates.md#certificate-to-upload).
* A republish of each app that uses custom certificates and that you last published before December 17, 2026. For more information, refer to [Custom certificates in ODC](custom-certificates.md).

## Add a certificate

![Screenshot of the ODC Portal certificate list for a stage](images/cert-list-pl.png "ODC Portal Certificate List")

To let the apps in a stage trust an external system, add its certificate to the stage. Do the following:

1. In ODC Portal, navigate to **Management** > **Secure** > **Certificates**.
1. From the dropdown select the stage where the connections run.
1. Select **Add certificate**.
1. Select the PEM file.
1. Select **Get metadata** to read the details of the certificates contained in the file.
1. Check that the details match the certificate you intend to upload.
1. Enter a name for the certificate.
1. Select **Add**.

## Rename a certificate

![Screenshot of the certificate edit form with the certificate name field](images/edit-cert-pl.png "Certificate Edit Form")

To change the name that ODC Portal shows for a certificate, do the following:

1. In ODC Portal, navigate to **Management** > **Secure** > **Certificates**.
1. Select the stage that holds the certificate.
1. Select the certificate.
1. Select Edit.
1. Choose a new name.
1. Select **Save**.

## Renew a certificate

Renew a certificate before it expires. To renew a certificate, upload a new PEM file for it. Do the following:

1. In ODC Portal, navigate to **Management** > **Secure** > **Certificates**.
1. Select the stage that holds the certificate.
1. Select the certificate.
1. Select Edit.
1. Upload the new PEM file.
1. Select **Save**.

A change takes effect immediately, so the new certificate applies to connections as soon as you save it. If the new file contains a certificate that's already in the stage, ODC Portal returns a 409 Conflict error and saves nothing.

## Delete a certificate

<div class="warning" markdown="1">

Connections that rely on a deleted certificate stop working. Before you delete a certificate, make sure no connection in the stage still needs it.

</div>

Do the following:

1. In ODC Portal, navigate to **Management** > **Secure** > **Certificates**.
1. Select the stage that holds the certificate.
1. Open the certificate.
![Screenshot of the certificate page with the Delete option](images/delete-cert-pl.png "Certificate Delete Option")
1. Select **Delete**.
![Screenshot of the dialog asking you to confirm certificate deletion by entering its name](images/confirm-delete-cert-pl.png "Confirm Certificate Deletion")
1. Type the name of the certificate to confirm the deletion.

## Certificate status and reminder emails

ODC Portal shows a status for each certificate:

* **Active**: the certificate expires in 30 days or more.
* **Needs attention**: the certificate expires in fewer than 30 days.
* **Expired**: the certificate passed its expiration date.

ODC sends a reminder email 14 days before a certificate expires. The email goes to the users who have the Manage certificates permission on that stage. For more information about the effect of an expired certificate, refer to [Expired certificates](custom-certificates.md#expired-certificates).

## Resolve upload errors

ODC Portal rejects an upload in the cases described in the following table:

| Rejection | Resolution |
| --- | --- |
| The file contains a private key. | Remove the private key, and upload the public certificate only. |
| The file is empty or isn't valid PEM. | Check that the file is a PEM-encoded certificate, and upload it again. |
| The certificate is already in the stage. ODC Portal returns a 409 Conflict error and saves nothing. | Use the certificate that's already in the stage. |

## Manage custom certificates with the API

To automate tasks such as renewing certificates, use the Environment configurations API to add, update, list, and delete certificates. For more information, refer to [Environment configurations API](../reference/apis/env-config-v1.md).

## Related resources

* [Custom certificates in ODC](custom-certificates.md)
* [Roles and permissions for members (IT-users)](../user-management/roles.md)
