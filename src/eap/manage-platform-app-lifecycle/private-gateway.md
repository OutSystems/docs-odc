---
summary: OutSystems Developer Cloud (ODC) Private Gateway connects apps to private REST APIs through Cloud Connector tunnels and TLS host handling.
tags:
  - Infrastructure
  - Multi-Tenant
  - Private Gateway
  - REST
  - Security
locale: en-us
guid: 9a023d82-da5b-4164-8f3f-9d6c35444b50
app_type: mobile apps, reactive web apps
figma: https://www.figma.com/file/AOyPMm22N6JFaAYeejDoge/Configuration-management?type=design&node-id=3001%3A1059&t=hXGTDybYCg38Lul5-1
platform-version: odc
audience:
  - Architect
  - Developer
  - Platform administrator
outsystems-tools:
  - none
coverage-type:
  - understand
  - apply
topic:
  - activate-private-gateway
  - reconnect-private-gateway-connectors-domain-change
  - use-private-gateway-endpoints
isautopublish: true
---

# Configure a private gateway to your network

Private Gateways is an OutSystems Developer Cloud (ODC) feature that lets you connect your apps to private data and private services (endpoints) that aren't accessible by the internet. These endpoints may be in an on-premise network, a private cloud, or a public cloud.

ODC is cloud-native which means your apps don't run on servers. Instead, they run in containers that scale automatically and almost instantly to match the load. ODC is also multi-tenant, so containers and apps don't have a single, dedicated IP address that you can allowlist the traditional way. This means ODC requires a modern solution over a traditional VPN to connect securely to private assets.

VPN limitations over a cloud-native infrastructure are overcome by Private Gateway. VPNs are often the main vector for data breaches, often allowing unrestricted access to the company's network. They're also complex to configure and set up, and inflexible during failover.

Private Gateway is a secure-by-design solution for the cloud-native, multi-tenant OutSystems Developer Cloud (ODC). Its standout benefits include:

* Provides fine-tuned control over what data is accessible. You can control the ingress while not exposing any private endpoints.
* Highly flexible and configurable. For example, supports connecting to your private endpoints hosted in multi-tenant, multi-zone, or multi-region environments.
* Strong scaling and failover capabilities, with throughput tested in excess of 100 MB/s.
* Apps and their data remain isolated.
* Traffic and requests are unidirectional (only supports requests originating from ODC apps).

There are two components to the Private Gateways feature.

* The server component, **Private Gateway** hosted and managed by OutSystems. There is one instance of Server Gateway for each stage in your organization. By default a Private Gateway is inactive and you activate it in ODC Portal.
* The client component, **Cloud Connector** installed and managed by you. You use the configuration generated on activating a Private Gateway to run Cloud Connector on system(s) in your private network(s). Your apps connect to the endpoints through a secure tunnel established between the endpoints and a Private Gateway. Endpoints are identified by IP address or hostname/FQDN, so you connect to any service reachable from the machine running Cloud Connector. The Cloud Connector requires only outbound access to the internet in the private network(s) in which it's running. To learn more, refer to [OutSystems Cloud Connector.](https://github.com/OutSystems/cloud-connector)

Common use cases include accessing data through a private REST API service, requesting internal services (SMTP, SMB, NFS,..), and [connecting to external databases](../integration-with-systems/external-databases/intro.md) in private networks.

A Private Gateway supports multiple tunnels and uses a load balancer to handle requests. Each tunnel connection is secured via SSH using ECDSA with SHA256 keys. You can connect multiple endpoints to each Cloud Connector and multiple Cloud Connector to each Private Gateway.

If your private network routes outbound traffic through a proxy, configure Cloud Connector with its `--proxy` option, described in the [Cloud Connector README](https://github.com/OutSystems/cloud-connector#detailed-options). This option only applies to the connection from Cloud Connector to the Private Gateway. Cloud Connector connects to each private endpoint directly from the system it runs on, bypassing the configured proxy.

Cloud Connector forwards traffic to each endpoint as a raw TCP tunnel: HTTP and TLS content passes through exactly as the app sends it. An HTTP `Host` header or a TLS Server Name Indication (SNI) reaches the endpoint unchanged. An endpoint that requires a different hostname, certificate, or TLS termination than the app presents needs a relay server between Cloud Connector and the endpoint.

<div class="info" markdown="1">

If you have a Private Gateway configured and you plan to change the domain of a stage, the Cloud Connector must be reconfigured. Read [Planning domain changes](domains/domain-planning.md#private-gateways).

</div>

The following diagram shows a sample ODC customer setup for a Private Gateway that's active on two stages.

![Diagram illustrating a sample OutSystems Developer Cloud customer setup for an active Private Gateway on two stages](images/private-gateways-diag.png "Sample ODC Customer Setup for a Private Gateway")

Like the apps running in a stage, each Private Gateway benefits from automatic failover.

<div class="info" markdown="1">

You can also activate and deactivate a Private Gateway, retrieve its status, and rotate its key programmatically using the [Environment Configurations API](../reference/apis/env-config-v1.md).

</div>

## Activate a Private Gateway

To activate a Private Gateway, in the ODC Portal go to **Management** > **Configure** > **Private gateways**. Then follow these steps.

1. Select the tab of the stage for which you want to activate a Private Gateway. The **Status** shows **Inactive**.
1. Click the Toggle icon to activate. It should only take a few seconds.
1. The Private Gateway generates a **Token** and **Address** and the pair displays on the screen. This is only done on the first activation and the pair remains unique to the organization and stage.

<div class="info" markdown="1">

Make sure to copy the Token and save it in a safe location. For security reasons, you won't be able to access it again after you close or refresh the page.

</div>

You or a member of your team can now use the Token and Address to run Cloud Connector on the system(s) in your private network(s).

If you deactivate a Private Gateway, the tunnel(s) are deleted and your apps can't access the connected endpoints. If you reactivate, the Token and Address remain the same. The Private Gateway automatically reestablishes a tunnel with any Cloud Connector instances still running with that unique Token and Address.

To renew the Token, click the Renew icon.

Instances of Cloud Connector running with the old Token continue to work until the connection fails or it's restarted. If you restart the instance, ensure you use the new Token.

<div class="info" markdown="1">

The Cloud Connector has a built-in connection retry mechanism. After you renew the Token, any subsequent retry attempt fails, because it uses the old Token. To minimize disruption, carefully plan the timing for renewing your Token and restarting any affected Cloud Connector instances.

</div>

## Use endpoints in your apps

For each Private Gateway, a list of connected endpoint(s) of the form `secure-gateway:<port>` and associated swagger specification file(s) is available. Get it from the member of your team responsible for running Cloud Connector.

For each endpoint you want to use in your app, follow the procedure under [Consume several methods of a REST API](../integration-with-systems/consume_rest/consume-a-rest-api.md#consume-several-methods-of-a-rest-api--all-methods) using the swagger specification file for the endpoint. After you complete the procedure, replace the first part of **Base URL** setting with `https://secure-gateway:<port>/` if the endpoint is connected to `cloud-connector` over TLS/SSL or `http://secure-gateway:<port>/` if it's not.

When connecting to endpoints over TLS/SSL, particularly when they're behind an API gateway, you may need to adjust the host header (`Host`) of the REST consume. This is because the app connects to `secure-gateway` and doesn't know the destination hostname of the endpoint directly. If the endpoint, like an AWS API Gateway, validates that the `Host` header matches its hostname, it rejects a mismatched request. To resolve, add an `OnBeforeRequest` callback in the REST consume. In the callback, explicitly set the host header to the value expected by the API Gateway, for example, `api.example.com`. This adjustment ensures that requests are correctly recognized by the API Gateway. For guidance on implementing a `OnBeforeRequest` callback, refer to [Simple Customizations](../integration-with-systems/consume_rest/simple-customizations.md).

The `OnBeforeRequest` callback rewrites only the `Host` header at the HTTP layer. The TLS handshake sets the SNI earlier, before the callback runs. An endpoint that validates the SNI instead needs a relay, as described above, to terminate TLS with the certificate and hostname it requires.

<div class="info" markdown="1">

When an endpoint uses TLS/SSL, ODC validates its certificate. A certificate is valid when it meets both of the following conditions:

* It isn't expired.
* A trusted certificate authority (CA) signed it. A private CA is trusted when you upload its certificate to the stage.

For more information about managing certificates from private CA, refer to [Custom certificates in ODC](custom-certificates.md).

</div>

<div class="info" markdown="1">

For security reasons, only the deployed app can access the `secure-gateway` domain in runtime, so you cannot test consuming the methods of the endpoint in ODC Studio.

</div>
