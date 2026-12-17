---
summary: OutSystems Developer Cloud (ODC) database metrics explain AAS load, ACU capacity, and data freshness to diagnose database performance issues.
tags:
  - Data
  - Monitoring
  - Optimization
  - Performance
  - Troubleshooting
locale: en-us
figma: https://www.figma.com/design/IStE4rx9SlrBLEK5OXk4nm/Monitor-and-troubleshoot-apps?node-id=3635-10
guid: 90f61f23-4edf-4ed3-ac86-88b561c418a7
app_type: mobile apps, reactive web apps
platform-version: odc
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
  - interpret-acu-aas
  - read-acu-aas-together
  - data-freshness
  - data-retention
  - select-analysis-window
isautopublish: true
---

# Database health metrics

ODC database monitoring provides key metrics that signal database health and resource consumption. You can then diagnose whether slowness originates from query efficiency, database load, or capacity limits.

<div class="info" markdown="1">

For apps published before December 17, 2026, the top queries list doesn't show the element name. Load, capacity, and the top queries still show for all apps. To view the element name, republish your app.

</div>

To view your database metrics, in the ODC Portal, go to **Monitor** > **Analytics** > **Database** tab.

![The Analytics menu and the Database tab in the ODC Portal.](images/database-tab-pl.png)

## Key database metrics {#key-database-metrics}

Database monitoring tracks database load and database capacity.

### Database load {#database-load}

Database load is the average active sessions (AAS) per processor, calculated over 10-minute periods. Read it against 1. Above 1 means sessions are waiting for a processor, a lock, or I/O.

### Database capacity {#database-capacity}

Database capacity is the percentage of the stage's maximum capacity units (ACU) in use. Above 90% means the database is near its limit. High capacity on its own is normal, because the database scaled up to meet demand.

Both charts and the ranked queries list show data for the database that ODC apps connect to.

![Two charts from the ODC Portal. The top chart shows database load in AAS per processor. The bottom chart shows database capacity as a percentage of the capacity limit. Both charts show the same three days.](images/database-load-capacity-pl.png "Database load and database capacity charts")

### How to read the charts {#read-charts}

The following table describes what each combination of load and capacity means and what to do.

| Condition | What it means | What to do |
| --- | --- | --- |
| Load above 1, and capacity is above 90% | More work than processors, and the database is close to its limit. | Reduce load from the top queries, or raise the maximum capacity. |
| Load above 1, and capacity is below 90% | Sessions are waiting for data. | Check the top queries to find the ones driving the load. |
| Capacity is above 90%, and load is 1 or below | The database scaled up and is keeping up. | Nothing. |
| Load is 1 or below, and capacity is below 90% | Healthy, with room to scale. | Nothing. |

## Data freshness in database monitoring {#data-freshness}

In database performance monitoring, data freshness is how recently the platform measures the data. Resource metrics and ranked queries have different freshness. Knowing the freshness of each data type helps you decide whether the data reflects the slowness you're investigating.

### Freshness of resource metrics {#freshness-resource-metrics}

Database load and database capacity update every 10 minutes. Each point averages that 10-minute window. Because idle minutes count as 0, a short burst right after an idle period doesn't read as sustained load. An idle period shows as 0. A gap in a chart means a point is missing because the database was restarting, being patched, or not yet created. Each chart shows when it was last updated. Database load and database capacity are available for periods from 1 hour to 7 days.

### Ranked queries {#ranked-queries}

The top queries by load update every 30 minutes, and the charts update every 10 minutes. For more information, refer to [Top queries by load](database-performance-identify.md#top-queries-load).

## Related resources {#related-resources}

For more information, refer to the following pages:

* [Identify the highest-load queries](database-performance-identify.md)

* [Monitoring and troubleshooting apps](../monitor-apps.md)

* [Streaming observability data](../stream-app-analytics/stream-app-analytics-overview.md)
