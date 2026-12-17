---
helpids: 30642, 30643
summary: Stream observability data in real-time from OutSystems Developer Cloud (ODC) to various APM tools using OpenTelemetry framework.
tags:
  - Data
  - Debugging
  - Logging
  - Monitoring
  - Performance
  - Troubleshooting
guid: 43e08fbf-f050-4946-aad2-289ab110be44
locale: en-us
app_type: mobile apps,reactive web apps
platform-version: odc
figma: https://www.figma.com/design/IStE4rx9SlrBLEK5OXk4nm/Monitor-and-troubleshoot-apps?node-id=3789-252
outsystems-tools:
  - odc portal
coverage-type:
  - understand
topic:
  - stream-connectivity-requirements
  - supported-apm-tools
  - understand-analytics-stream
content-type:
audience:
  - Developer
  - Platform administrator
  - Tech lead
isautopublish: true
---

# Streaming observability data

<div class="info" markdown="1">

**Analytics Stream** requires an add-on [subscription](../../manage-platform-app-lifecycle/subscription-console.md). Contact your OutSystems account team for more information.

This functionality uses the Data platform, which can process data outside your ODC organization region to provide its capabilities. For more information, refer to [Data platform](../../manage-platform-app-lifecycle/platform-architecture/intro.md#data-platform).

</div>

Streaming observability data is the process of continuously collecting and sending metric, log, and trace data to analysis and monitoring tools in near real-time. This gives you immediate insights into how your apps, agents, workflows, and systems are working. By streaming observability data in near real-time, you can proactively monitor, analyze, and respond to potential issues, ultimately enhancing app reliability and performance.

With ODC's **Analytics Stream** enabled, you can stream observability data from ODC apps, agents, and workflows to various third-party application performance monitoring (APM) tools, including Elastic Cloud, Datadog, Dynatrace, Splunk, New Relic, and Amazon S3. This real-time flow provides you with dynamic insights into app performance and behavior.

ODC adopts the [OpenTelemetry](https://opentelemetry.io/) standard to stream observability data to various APM tools. OpenTelemetry is an [open-source](https://github.com/open-telemetry) observability framework comprising a collection of tools, APIs, and SDKs that you can use to instrument, generate, collect, and export observability data to help analyze your apps' performance and behavior. OpenTelemetry is tool-agnostic, meaning it can be used with various commercial and open-source APM tools without significant configuration changes.

## Prerequisites { #prerequisites }

Before you start streaming observability data, ensure you have:

* A subscription to **Analytics stream**. Contact your account manager for provisioning.

* The Manage **Analytics stream** permission.

* Connectivity requirements:

    Streaming logs from ODC requires the APM tool to expose an ingestion endpoint that is reachable from the public internet. Private connectivity options like private gateway aren't possible. Security risks associated with publicly exposing an endpoint can be mitigated through the following measures:

    * Encryption in transit: All log traffic is transmitted over HTTPS.

    * Authentication: The endpoint must enforce authentication (for example, API keys or OAuth tokens) to prevent unauthorized use.

    * Controlled exposure: When the APM tool is on-premises, the endpoint is accessible through a firewall, a reverse proxy, or both in the customer’s DMZ, ensuring that the internal APM system is never directly exposed.

    * IP allowlisting: Firewall rules can restrict inbound traffic to the specific egress IP addresses of the OutSystems data platform, reducing exposure to the broader internet. For more information, refer to [Allowlisting ODC public IP addresses](../../manage-platform-app-lifecycle/odc-public-ips.md).

    * Auditing and monitoring: All traffic passes through the firewall or proxy layer, which can log, monitor, and rate-limit requests.

## Benefits of streaming observability data

Streaming observability data supports monitoring both app availability and performance by providing real-time visibility into system behavior, errors, and resource usage. It ensures both **reliability** and **efficiency**, helping you maintain high availability and optimal app performance.

Streaming observability data is essential for:

* **Centralized monitoring**: Enables centralized monitoring across your systems, allowing you to monitor OutSystems apps along with other services in your ecosystem.

* **Compliance support**: Supports different compliance needs through flexible log retention policies.

* **Extensibility**: Allows you to extend to your own needs, such as creating different monitoring dashboard views.

* **Performance optimization:** By continuously analyzing logs, you can identify bottlenecks or inefficient resource usage, leading to real-time adjustments and improved system performance.

* **Availability optimization**: Continuously analyzing error, request, and cyclic job logs enables the immediate detection of outages, crashes, or failed service dependencies, facilitating swift resolution and improved reliability.

* **Enhanced debugging:** Real-time insights into app, agent, and workflow behavior make it easier to trace errors, analyze failures, and quickly identify the root cause of issues during debugging.

* **Proactive monitoring and automated alerting:** By continuously analyzing logs, systems can detect anomalies, performance drops, or failures early and trigger automated alerts, enabling swift action before issues impact users.

* **Rapid issue detection:** Real-time monitoring allows you to instantly detect and respond to errors, failures, or security breaches before they escalate into critical issues.  

## Streaming observability data with OpenTelemetry

ODC uses the [OpenTelemetry Protocol (OTLP)](https://opentelemetry.io/docs/specs/otel/protocol/), which defines the encoding, transport, and delivery mechanism of observability data generated by ODC apps, agents, workflows, and the ODC platform. Here's an overview of the process of collecting and streaming observability data.

![Diagram showing the flow of observability data from ODC applications to APM tools via ingestion, processing, and delivery stages, including the use of OpenTelemetry Collector.](images/app-analytics-flow-diag.png "Observability data streaming process")

1. The apps, agents, and workflows generate observability data.

1. The OTLP messages are then exported in the binary format [Protobuf](https://protobuf.dev/) over HTTP or gRPC, depending on the transport protocol supported by the APM tool. The messages are sent to the APM tools in batches with multiple records every 100 ms and aren't compressed. The size of these messages varies between 1100 bytes and 1700 bytes.

<div class="info" markdown="1">

* For a scenario of temporary unavailability from the APM tool destination, failed batches are queued and retried for up to 48 hours to avoid data loss during this period. Such scenarios can delay the delivery of logs.
* HTTP 500/gRPC Internal Error and HTTP 413 Payload Too Large responses from the APM tool ingestion will cause the current batch to be dropped.
* APM tools can implement rules and limits to the ingestion, which are followed by **Analytics Stream** when adherent to the OpenTelemetry protocol, but unexpected changes and other restrictive limits can impact the streaming service and prevent data from being ingested in the APM tool.

</div>

## Supported application performance monitoring tools

ODC supports the following tools:

* New Relic
* Dynatrace
* Elastic Cloud
* Amazon S3 (Requires setup with the OpenTelemetry collector)
* Splunk (Requires setup with the OpenTelemetry collector)
* Datadog (Requires setup with the OpenTelemetry collector)

<div class="info" markdown="1">

Other tools compatible with the OpenTelemetry protocol and OTLP-formatted data are typically capable of interpreting ODC's observability data, but you need to evaluate them. Also, many APM tools are not native-compatible. For example, Splunk, Datadog, and Amazon S3 have implemented and distributed a public exporter library with the OpenTelemetry collector.

The OpenTelemetry collector is an app that runs separately and must be launched/supported by customers. For more information, refer to [Set up an OpenTelemetry collector.](stream-app-analytics-opentelemetry.md)

To ensure you can respond proactively to any issues, OutSystems advises you to set up monitoring for data ingestion within your APM tool.

</div>

## Understanding your streamed data

**Log data** provides detailed information about events within your app. Examples include:

* Error logs
* Information logs
* [Workflow logs](../../building-apps/workflows/logs.md)

For detailed information, refer to [Streamed log data](stream-app-analytics-log-ref.md).

**Trace data** offers insights into the performance and flow of requests within your app. Examples include:

* Request processing time
* Database query duration
* External API call duration

For detailed information, refer to [Streamed trace data](stream-app-analytics-traces-ref.md).

**Metrics data** presents numerical measurements of your app's performance and resource usage. Key metrics include:

* **App metrics:**
    * **Total requests**: The total number of requests made to any asset originating from elements such as screens, client actions, REST/service actions, timers, and global event handlers.

        <div class="info" markdown="1">

        One trace typically corresponds to one request. However, in some cases, for example, when a failed timer is retried multiple times, each retry is counted as a separate request, but all the retries are part of a single trace.

        </div>

    * **Request duration**: The distribution of request processing times, categorized into millisecond buckets.

    * **Total invocations**:  The total number of times a server-side action (for example, data action, or consumed REST/SOAP method) is called during a request.

    * **Invocation duration**: The distribution of processing times for the server-side action invocations, categorized into millisecond buckets.

* **Database metrics**: When you stream [database performance monitoring](../database-performance/database-performance-overview.md), ODC sends these metrics for the writer instance every 10 minutes:

    * **Database capacity**: the size the database is scaled to, as a 10-minute average ACU value and a within-window peak, plus the configured maximum ACU.

    * **Database load**: active sessions per processor, as a 10-minute average and a within-window peak value.

    Use these metrics to set up alerts that match the ODC Portal. For example, alert when load is above 1 for 20 minutes, or when capacity divided by the configured maximum is above 0.9. You can also use them to verify that changes reduced database load.

For detailed information, refer to [Streamed metrics data](stream-app-analytics-metrics-ref.md).

## Related resources

* [Streaming observability data to APM tools](stream-app-analytics-overview.md)

* [Set up the OpenTelemetry collector](stream-app-analytics-opentelemetry.md)

* [Configure analytics streams in the ODC Portal](stream-app-analytics-configure.md)

* [Monitoring and troubleshooting apps](../monitor-apps.md)
