---
summary: Learn how custom certificates let ODC apps trust private CA and self-signed certificates, which connections use them, and what to upload.
tags:
  - External Databases
  - Infrastructure
  - Private Gateway
  - REST
  - Security
guid: 63f61233-06b7-4bcb-9170-23a249e8c987
locale: en-us
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
audience:
  - Platform administrator
  - Developer
outsystems-tools:
  - odc portal
content-type:
  - conceptual
  - reference
coverage-type:
  - remember
  - understand
  - unblock
topic:
  - custom-certificate-admin
  - custom-certificate-files
  - custom-certificate-scope
isautopublish: true
---

# Custom certificates in ODC

<div class="warning" markdown="1">

You must republish apps that you last published before December 17, 2026 so that they can use custom certificates. Until you do, those apps don't trust the certificates you upload.

</div>

Custom certificates let the apps in a stage trust external systems that use a certificate from a private certificate authority (CA) or a self-signed certificate. You upload the certificate to the stage in ODC Portal.

When an app makes an outbound TLS connection, ODC uses the certificates you upload, in addition to the certificates it already trusts, to establish a trust chain. Uploading a certificate doesn't turn off validation.

Each stage has its own set of certificates. A certificate applies to every connection in the stage that uses uploaded certificates, and is not limited to specific apps or connections.

## Connections that use custom certificates

Certificates you upload apply to the following connections:

* REST API requests made with REST Consume
* Emails sent with Send Email
* External database connections

<div class="info" markdown="1">

To connect to an external system that uses a private CA certificate or a self-signed certificate, upload the certificate to the stage. Without it, ODC can't validate the certificate and the connection fails.

</div>

Certificates you upload don't apply to the following connections:

* Database connections during the O11 to ODC conversion process
* Custom AI model connections

## Certificate to upload {#certificate-to-upload}

Upload the certificate that you want ODC to trust:

* If a private CA issued the certificate of the external system, upload the CA's certificate.
* If the external system uses a self-signed certificate, upload the self-signed certificate itself. A self-signed certificate is signed with its own private key, not by a separate CA.

When you upload a file that contains a root certificate, ODC trusts that certificate and any certificate that chains up to it. This works when the server sends the intermediate certificates or the uploaded file includes them.

The file must meet the following requirements:

* The file is in PEM format.
* The file contains only public certificates.
* The file contains one or more certificates. For example, a file can hold a certificate and its intermediate certificates.

<div class="warning" markdown="1">

Never upload a private key. ODC Portal rejects files that include one.

</div>

Each stage accepts up to the following:

* 20 certificate files. A file with several certificates counts as one certificate file.
* 20 KB for each certificate file.
* 400 KB for all certificate files together.

For the steps to upload a certificate, refer to [Manage custom certificates in ODC Portal](manage-custom-certificates.md).

## Permissions for custom certificates

Two permissions control access to the certificates of a stage:

* Manage certificates lets you add, edit, and delete certificates.
* View configurations lets you open the **Certificates** page and view certificates.

<div class="warning" markdown="1">

Anyone with the Manage certificates permission can add a certificate that every covered connection in the stage accepts. Grant the permission only to users who are responsible for deciding which systems the stage trusts.

</div>

For more information about permissions, refer to [Roles and permissions for members (IT-users)](../user-management/roles.md#permissions-registry).

## Expired certificates {#expired-certificates}

Apps don't trust an expired certificate. Renew a certificate before its expiration date to avoid connection failures.

## When certificate changes take effect

An app that you last published on or after December 17, 2026 doesn't need a republish or a redeploy when a certificate changes. A change takes effect immediately, including a deleted certificate.

## Custom certificates and private gateway connections

Apps reach private gateway endpoints at `secure-gateway:<port>`. The private gateway forwards TLS content untouched, so the certificate that an app receives is the certificate of the endpoint.

Private gateway connections follow the same certificate rules as other connections. If an endpoint uses TLS, ODC validates its certificate, and the certificates you upload to the stage apply.

## Related resources

* [Manage custom certificates in ODC Portal](manage-custom-certificates.md)
* [Use custom certificates in external database connections](../integration-with-systems/external-databases/custom-certificates.md)
* [Configure a private gateway to your network](private-gateway.md)
