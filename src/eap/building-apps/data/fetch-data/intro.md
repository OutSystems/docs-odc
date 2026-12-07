---
summary: OutSystems Developer Cloud (ODC) data fetching uses Aggregates to query entities, join sources, filter results, and display database data.
tags:
  - Aggregates
  - Data
  - Entities
locale: en-us
guid: 5d1bfb9e-e3d4-41d8-81e7-1b86fb678ea3
app_type: mobile apps, reactive web apps
figma:
platform-version: odc
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
  - mentor studio
coverage-type:
  - understand
  - evaluate
topic:
  - aggregates
isautopublish: true
---

# Fetch data from the database in OutSystems

When developing apps, you often need to fetch data from a database to display it on the screen. An efficient approach to retrieving data from databases in OutSystems is to use an [Aggregate](aggregate.md).

[Entities](../modeling/entity.md) serve as the data sources, while aggregates access and organize that data for specific app purposes. Aggregates can perform various operations, such as combining data from multiple entities using joins, applying filters to retrieve specific data, and sorting data for display or further processing.

To learn more about fetching data from the database and displaying it on the screen, refer to [fetch display](../../ui/interaction/fetch-display.md).

## Fetch data with Mentor Studio

You can describe the data you need to Mentor Studio, which proposes the aggregate for you to review before it changes your app. The platform guarantees the aggregate is valid, and you check that it returns the correct data. For the characteristics of a correct aggregate, refer to [Correct aggregate output](aggregate.md#correct-aggregate-output).
