---
summary: Find the highest-load and most frequent ODC database queries to investigate first.
tags:
  - Monitoring
  - Optimization
  - Performance
  - SQL
  - Troubleshooting
locale: en-us
guid: ab7bcfe0-a8ce-42d4-adcf-bbc2bec2b431
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/design/IStE4rx9SlrBLEK5OXk4nm/Monitor-and-troubleshoot-apps?node-id=4300-14
audience:
  - Developer
  - Platform administrator
  - Tech lead
outsystems-tools:
  - odc portal
coverage-type:
  - apply
  - evaluate
  - unblock
topic:
  - find-highest-load-queries
  - prioritize-queries-load-frequency
  - decide-investigate-query
  - locate-app-element-query
  - unknown-element-queries
  - unknown-element-after-redeploy
  - statement-text-visibility
  - grant-appmonitor-access
  - monitoring-limits-locks
isautopublish: true
---

# Identify the highest-load queries

The top queries by load list in the ODC Portal ranks the 20 queries that contribute the most load to the stage's database. Use it to find the queries that drive database load and decide which ones to investigate first.

<div class="info" markdown="1">

For apps published before December 17, 2026, the top queries list doesn't show the element name. Load, capacity, and the top queries still show for all apps. To view the element name, republish your app.

</div>

## Permissions for database data {#permissions-database-data}

You need the **Access asset logs, traces and analytics** permission to open the **Database** tab and see the ranked queries list.

You also need the **AppViewSourceCode** permission for an app to see the SQL statement text of that app's queries. Without it, ODC redacts the statement text.

## Top queries by load {#top-queries-load}

The top queries by load are the 20 app queries that contributed the most to database load during the selected time range. The list doesn't include routine platform operations or workflow executions. ODC groups queries with the same statement text into one row, regardless of the app revision that ran them. The list refreshes every 30 minutes and shows data for up to 7 days. You can view the list for periods from 1 hour to 7 days.

<div class="warning" markdown="1">

Values that you write directly into a query, such as an email address, appear in the SQL statement text. An MCP host connected to ODC can read that text. For more information, refer to [Keep personal data out of queries](../../building-apps/ui/creating-screens/best-practices-fetch-display-data.md#personal-data-queries).

</div>

![The top queries by load table in the ODC Portal, showing five queries with their load, rows, duration, and requests per second.](images/top-queries-by-load-pl.png)

Each query has the following measures:

* **Load (AAS):** The database load that the query causes, measured in average active sessions. Compare queries with each other, but don't sum them to match database load.

* **Avg rows:** The average number of rows the query returns.

* **Avg execution duration:** The average time the query takes to run.

* **Requests/sec:** The number of times that the query runs per second.

## Priority by load and frequency {#priority-load-frequency}

A query's load and frequency together determine which queries you investigate first:

* **High load and frequent:** Top priority. Each run uses significant resources, and the query runs often.

* **High load and infrequent:** High priority. Each run uses significant resources, and the query is still a large contributor to database load.

* **Low load and frequent:** Low priority. Each run uses few resources, and the query runs often.

* **Low load and infrequent:** Low priority. Each run uses few resources, and the query runs only occasionally.

## Decide whether to investigate {#decide-to-investigate}

If a low-load query coincides with reported slowness, investigate it.

When load is above 1 and capacity is below 90%, sessions are usually waiting for data. Check the top queries to find the ones driving the load.

## Related resources {#related-resources}

For more information, refer to the following pages:

* [Stream database metrics to external APM tools](../stream-app-analytics/stream-app-analytics-overview.md)

* [Database health metrics](database-performance-metrics.md)
