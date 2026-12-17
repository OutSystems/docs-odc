---
summary: OutSystems Developer Cloud (ODC) code analysis patterns for performance issues.
tags:
  - Monitoring
  - Optimization
  - Performance
  - Technical Debt
  - Troubleshooting
locale: en-us
guid: 0B7CE675-99C8-49E7-8F95-1E3F89439067
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
coverage-type:
  - unblock
  - remember
topic:
  - code-analysis-process
audience:
  - Developer
outsystems-tools:
  - odc studio
  - odc portal
isautopublish: true
---
# Performance findings

In this section you can find detailed documentation about all the Code Analysis patterns that impact your applications performance.

You can find information on the impact of the finding, why is it happening and how to fix it.

## Monitoring the impact of performance findings {#monitoring-impact}

Code Quality identifies performance issues in your code, but the true measure of impact is production behavior. After fixing performance findings, use [database performance monitoring](../../database-performance/database-performance-identify.md) to verify your optimizations reduced database load. You can correlate your code fixes with improvements in query duration, database load, and database capacity to confirm the fix had the intended effect.
