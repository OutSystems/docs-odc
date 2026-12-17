---
summary: ODC database performance monitoring helps you use ACU, AAS, and ranked queries to diagnose app slowness and plan capacity.
tags:
  - Debugging
  - Monitoring
  - Optimization
  - Performance
  - Troubleshooting
locale: en-us
guid: 4819b1ef-dcf2-4c5b-8e44-10a45b9b763d
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
audience:
  - Developer
  - Platform administrator
  - Tech lead
outsystems-tools:
  - odc portal
coverage-type:
  - understand
  - unblock
topic:
  - why-monitor-database-performance
  - correlate-load-request-volume
isautopublish: true
---

# Database performance monitoring

Database performance monitoring gives you visibility into how the database that a stage's apps share performs. Use it to diagnose whether app slowness comes from query efficiency, request volume, or the database reaching its capacity limit. Database performance monitoring only reads data. It doesn't change the database.

<div class="info" markdown="1">

For apps published before December 17, 2026, the top queries list doesn't show the element name. Load, capacity, and the top queries still show for all apps. To view the element name, republish your app.

</div>

<div class="info" markdown="1">

Database performance monitoring isn't available in Personal Edition.

</div>

## Why database monitoring matters {#why-monitoring-matters}

In OutSystems Cloud stages, ODC manages the database infrastructure. You don't have direct access to the database. To diagnose performance issues, you analyze database metrics and ranked queries in the ODC Portal.

When app requests are slow, check these database signals to determine whether the database causes the delay:

* **Database load:** Check whether sessions are waiting for processors. For more information, refer to [Database health metrics](database-performance-metrics.md).

* **Database capacity:** Check how close the database is to its maximum capacity.

* **Top queries by load:** Find the queries that use the most resources. For more information, refer to [Identify the highest-load queries](database-performance-identify.md).

To view the metrics, go to **Analytics**, then select the **Database** tab.

## What database monitoring solves {#what-monitoring-solves}

Database performance monitoring helps you do the following:

* Diagnose issues independently without opening support tickets.

* Reduce mean time to recovery (MTTR) by finding performance issues sooner.

* Plan capacity by checking how often the database runs close to its maximum capacity.

* Correlate app behavior with database load by comparing app health with database metrics for the same period.

## How monitoring fits your troubleshooting approach {#troubleshooting-approach}

When an app runs slowly, check logs and traces first to see whether app logic or the runtime causes the delay. If they point to a database call, use database performance monitoring to see whether database load or capacity causes it.

## Database performance monitoring in self-hosted stages {#sh-database-monitoring}

For self-hosted stages, database performance monitoring is not available in the ODC Portal. You manage your own database instance. You can monitor its performance there. For example, use your database engine's own performance tools, or connect your own monitoring or APM tools to the instance.

## Related resources {#related-resources}

For more information about database performance monitoring in the ODC Portal, refer to the following pages:

* [Plan your database monitoring strategy](database-performance-plan.md)

* [Database health metrics](database-performance-metrics.md)

* [Identify the highest-load queries](database-performance-identify.md)

* [Streaming observability data](../stream-app-analytics/stream-app-analytics-overview.md)
