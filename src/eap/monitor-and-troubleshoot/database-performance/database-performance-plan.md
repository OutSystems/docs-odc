---
summary: OutSystems Developer Cloud (ODC) database monitoring guides reactive troubleshooting and proactive APM with Analytics Stream and load alerts.
tags:
  - Monitoring
  - Performance
  - Troubleshooting
locale: en-us
guid: 587d3891-e00a-49a6-aee0-861ad8b98e95
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
audience:
  - Tech lead
  - Developer
  - Platform administrator
outsystems-tools:
  - odc portal
coverage-type:
  - understand
  - evaluate
topic:
  - choose-monitoring-approach
  - streamed-database-metrics
isautopublish: true
---

# Plan your database monitoring strategy

To plan your database monitoring strategy, clarify your monitoring approach. You can choose continuous visibility across all apps, or focus on reactive troubleshooting when slowness occurs.

<div class="info" markdown="1">

Database performance monitoring isn't available in Personal Edition.

</div>

## When to use database monitoring {#when-to-use}

Consider database monitoring when:

* Your apps handle business-critical operations.

* Your app features require fast response times, such as live dashboards or frequent data updates.

* You want a proactive monitoring approach over reactive troubleshooting.

* You have limited visibility when diagnosing performance issues.

## Define your monitoring strategy {#define-monitoring-strategy}

After you decide to use database monitoring, choose between reactive troubleshooting or proactive monitoring.

### Reactive troubleshooting approach {#reactive-troubleshooting-approach}

When app slowness is reported, investigate it using database monitoring. The typical investigation workflow is as follows:

* Slowness is reported by users or observed in request logs.

* You check the database load and database capacity charts in the ODC Portal.

* You review the ranked queries to identify the queries that consume the most load.

* Investigation focuses on the highest-load queries in the time range that covers the slowness.

**Benefits:** Lower upfront investment and less time spent investigating each slowdown.

**Limitations:** Monitoring is manual, with no automated alerts. Database load, database capacity, and ranked queries all show up to the last 7 days.

### Proactive monitoring with external APM {#proactive-external-apm}

Use this approach when you need continuous visibility across the apps in a stage, or when your apps require high availability. Use it to track database load and capacity trends over time. You can also use it to set up your own alerts in your application performance monitoring (APM) tool.

To enable continuous database monitoring, the typical setup workflow is as follows:

* Enable [Analytics Stream](../stream-app-analytics/stream-app-analytics-overview.md) to send database metrics to your application performance monitoring (APM) platform.

* Set up dashboards in your APM tool showing the streamed database capacity and database load metrics.

* Configure alerts, for example, when load is above 1 for 20 minutes, or when capacity is above 90% of the maximum capacity units (ACU).

* You review trends proactively.

**Benefits:** Lower ongoing effort once configured, automated alerts, and centralized observability across your entire platform.

**Limitations:** Higher upfront setup required. You must configure streaming and set up dashboards in your APM tool. The stream includes five database gauges for capacity and load, each as a 10-minute average and a within-window peak, plus the configured capacity limit. It doesn't include the ranked query list or any SQL statement text. To find the highest-load queries, use the ranked queries in the ODC Portal.

## Related resources {#related-resources}

For more information about database performance monitoring in the ODC Portal, refer to the following pages:

* [Database health metrics](database-performance-metrics.md)

* [Monitoring and troubleshooting apps](../monitor-apps.md)

* [Roles and permissions for members (IT-users)](../../user-management/roles.md)
