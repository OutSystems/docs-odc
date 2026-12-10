---
summary: OutSystems Developer Cloud (ODC) maps external system data types to SQL node and app data types for SQL Server, Oracle, PostgreSQL, Salesforce, and SAP.
tags:
  - Data
  - External Databases
  - SQL
guid: 55d87c11-7a11-4448-ad61-72e6baad60b6
locale: en-us
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
audience:
  - Developer
outsystems-tools:
  - odc studio
  - odc portal
content-type:
  - reference
coverage-type:
  - remember
topic:
  - external-type-mapping
isautopublish: true
---

# External data type mapping

When integrating external data sources, OutSystems Developer Cloud (ODC) automatically maps data types to ensure compatibility. This article provides the definitive reference tables showing how data types from SQL Server, Oracle, PostgreSQL, Salesforce, and SAP correspond to internal OutSystems types.

## SQL data type mapping

ODC uses an internal SQL type system to manage and map data types across different sources. This system ensures that data flows consistently between:

* The **data types used in external systems** (e.g., SQL Server, Oracle, PostgreSQL, Salesforce, SAP OData)
* The **types used in SQL nodes**, expressions, and aggregates
* The **OutSystems data types** used in your app logic

This mapping supports key features like aggregates, data mashups, and SQL queries. In most cases, ODC handles type compatibility for you—especially when retrieving data or binding it to widgets. However, **you may need to handle type conversion manually** in certain situations:

* In **SQL nodes**, use the [CAST operator](../../building-apps/data/fetch-data/sql/ansi-92-operators.md#type-conversion) of ANSI-92 to convert values to the expected type.
* In **expressions and aggregate filters**, use [built-in data conversion functions](../../reference/built-in-functions/data-conversion.md) like `TextToInteger()` or `DecimalToText()` to ensure type compatibility, when necessary.
* In **data mashups**, types from different sources are matched automatically when possible, but you may need conversions when combining or comparing values in logic.

The following tables show, for each external system, how SQL node types map to OutSystems data types.

For more on converting values, see:

* [Type conversion (SQL)](../../building-apps/data/fetch-data/sql/ansi-92-operators.md#type-conversion)
* [Convert data types (expressions)](../../building-apps/data/convert-data-types.md)

<div class="info" markdown="1">

Only the data types that have a mapping are supported. Data types not present in the following tables aren't yet supported.

</div>

### Microsoft SQL Server {#sql-server-mapping}

The following table shows how Microsoft SQL Server data types map to SQL node types and OutSystems data types.

| Type in SQL queries | OutSystems data type | Microsoft SQL Server data type |
| --- | --- | --- |
| BOOLEAN | Boolean | BIT, DECIMAL(1,0), NUMERIC(1,0) |
| TINYINT | Integer | TINYINT |
| SMALLINT | Integer | SMALLINT |
| INTEGER | Integer | INT |
| BIGINT | Long Integer | BIGINT |
| DECIMAL(p, s) | Decimal; Integer (if p < 10 and s = 0); Long Integer (if p = 10-18 and s = 0); Text (if p > 28 or s > 8) | DECIMAL(p, s) |
| NUMERIC(p, s) | Decimal; Integer (if p < 10 and s = 0); Long Integer (if p = 10-18 and s = 0); Text (if p > 28 or s > 8) | NUMERIC(p, s) |
| FLOAT, REAL | Text | REAL |
| DOUBLE | Text | FLOAT |
| CHAR | Text | CHAR, NCHAR |
| VARCHAR | Text | DATETIMEOFFSET, NTEXT, TEXT, UNIQUEIDENTIFIER, VARCHAR, XML |
| BINARY | Binary Data | BINARY |
| VARBINARY | Binary Data | IMAGE, VARBINARY |
| DATE | Date | DATE |
| TIME | Text | TIME |
| TIMESTAMP | DateTime | DATETIME, DATETIME2, SMALLDATETIME |
| Not mapped | No official support. Attributes can be missing from the ODC Portal or behave unexpectedly. | Other data types |

### MySQL {#mysql-mapping}

The following table shows how MySQL data types map to SQL node types and OutSystems data types.

| Type in SQL queries | OutSystems data type | MySQL data type |
| --- | --- | --- |
| BOOLEAN | Boolean | BIT(1), BOOL, TINYINT(1) |
| TINYINT | Integer | TINYINT |
| SMALLINT | Integer | SMALLINT |
| INTEGER | Integer | INT, MEDIUMINT |
| BIGINT | Long Integer | BIGINT, BIT(>1) |
| DECIMAL(p, s) | Decimal; Integer (if p < 10 and s = 0); Long Integer (if p = 10-18 and s = 0); Text (if p > 28 or s > 8) | DECIMAL(p, s) |
| NUMERIC(p, s) | Decimal; Integer (if p < 10 and s = 0); Long Integer (if p = 10-18 and s = 0); Text (if p > 28 or s > 8) | NUMERIC(p, s) |
| FLOAT, REAL | Text | FLOAT |
| DOUBLE | Text | REAL |
| CHAR | Text | CHAR |
| VARCHAR | Text | ENUM, JSON, SET, TINYTEXT, UUID, VARCHAR |
| BINARY | Binary Data | BINARY |
| VARBINARY | Binary Data | BLOB, LONGBLOB, MEDIUMBLOB, TINYBLOB, VARBINARY |
| DATE | Date | DATE, YEAR |
| TIME | Text | TIME |
| TIMESTAMP | DateTime | DATETIME, TIMESTAMP |
| Not mapped | No official support. Attributes can be missing from the ODC Portal or behave unexpectedly. | Other data types |

### Oracle {#oracle-mapping}

The following table shows how Oracle data types map to SQL node types and OutSystems data types.

| Type in SQL queries | OutSystems data type | Oracle data type |
| --- | --- | --- |
| BOOLEAN | Boolean | NUMBER(1, 0) |
| DECIMAL(p, s) | Decimal; Integer (if p < 10 and s = 0); Long Integer (if p = 10-18 and s = 0); Text (if p > 28 or s > 8) | NUMBER(p, s) |
| NUMERIC(p, s) | Decimal; Integer (if p < 10 and s = 0); Long Integer (if p = 10-18 and s = 0); Text (if p > 28 or s > 8) | NUMBER(p, s) |
| FLOAT, REAL | Text | FLOAT, REAL |
| CHAR | Text | CHAR, NCHAR |
| VARCHAR | Text | CLOB, LONG, NCLOB, NVARCHAR, ROWID, UROWID, VARCHAR |
| BINARY | Binary Data | BLOB |
| VARBINARY | Binary Data | RAW |
| DATE | Date | DATE |
| TIMESTAMP | DateTime | TIMESTAMP |
| Not mapped | No official support. Attributes can be missing from the ODC Portal or behave unexpectedly. | Other data types |

### PostgreSQL {#postgresql-mapping}

The following table shows how PostgreSQL data types map to SQL node types and OutSystems data types.

| Type in SQL queries | OutSystems data type | PostgreSQL data type |
| --- | --- | --- |
| BOOLEAN | Boolean | BIT(1), BOOL |
| SMALLINT | Integer | INT2, SMALLSERIAL |
| INTEGER | Integer | INT4, SERIAL |
| BIGINT | Long Integer | BIGSERIAL, INT8 |
| DECIMAL(p, s) | Decimal; Integer (if p < 10 and s = 0); Long Integer (if p = 10-18 and s = 0); Text (if p > 28 or s > 8) | MONEY, NUMERIC(p, s) |
| FLOAT, REAL | Text | FLOAT4 |
| DOUBLE | Text | FLOAT8 |
| CHAR | Text | BPCHAR |
| VARCHAR | Text | ENUM, JSON, PG_LSN, TEXT, UUID, VARCHAR, XML |
| BINARY | Binary Data | BYTEA |
| DATE | Date | DATE |
| TIME | Text | TIME |
| TIMESTAMP | DateTime | TIMESTAMP |
| Not mapped | No official support. Attributes can be missing from the ODC Portal or behave unexpectedly. | Other data types |

### Salesforce built-in tables {#salesforce-built-in-tables}

The following table shows how Salesforce data types map to SQL node types and OutSystems data types.

| Type in SQL queries | OutSystems data type | Salesforce data type |
| --- | --- | --- |
| BOOLEAN | Boolean | BIT |
| DOUBLE | Text | FLOAT |
| VARCHAR | Text | UUID, VARCHAR |
| DATE | Date | DATE |
| TIME | Text | TIME |
| TIMESTAMP | DateTime | TIMESTAMP |
| Not mapped | No official support. Attributes can be missing from the ODC Portal or behave unexpectedly. | Other data types |

### SAP OData {#sap-odata-mapping}

The following table shows how SAP OData data types map to SQL node types and OutSystems data types.

| Type in SQL queries | OutSystems data type | SAP OData data type |
| --- | --- | --- |
| INTEGER | Integer | INT |
| DECIMAL(p, s) | Decimal; Integer (if p < 10 and s = 0); Long Integer (if p = 10-18 and s = 0); Text (if p > 28 or s > 8) | DECIMAL |
| VARCHAR | Text | UUID, VARCHAR |
| DATE | Date | DATE |
| TIME | Text | TIME |
| Not mapped | No official support. Attributes can be missing from the ODC Portal or behave unexpectedly. | Other data types |

### Snowflake column types {#snowflake-column-types}

The following table shows how Snowflake data types map to SQL node types and OutSystems data types.

| Type in SQL queries | OutSystems data type | Snowflake data type |
| --- | --- | --- |
| BOOLEAN | Boolean | BOOLEAN |
| DECIMAL(p, s) | Decimal; Integer (if p < 10 and s = 0); Long Integer (if p = 10-18 and s = 0); Text (if p > 28 or s > 8) | NUMBER(p, s), NUMERIC(p, s) |
| DECIMAL(38, 0) | Text | TINYINT [NUMBER(38,0)], SMALLINT [NUMBER(38,0)], INT [NUMBER(38,0)], INTEGER [NUMBER(38,0)], BYTEINT [NUMBER(38,0)], BIGINT [NUMBER(38,0)] |
| DOUBLE | Text | FLOAT, FLOAT4, FLOAT8, REAL, DOUBLE, DOUBLE PRECISION |
| VARCHAR | Text | TIMESTAMP_TZ, CHAR [VARCHAR(1)], CHARACTER [VARCHAR(1)], VARCHAR(p), STRING [VARCHAR(65536)], TEXT [VARCHAR(65536)] |
| BINARY | Binary Data | BINARY [BINARY(65536)], VARBINARY [BINARY(65536)] |
| DATE | Date | DATE |
| TIME | Text | TIME |
| TIMESTAMP | DateTime | TIMESTAMP_NTZ, TIMESTAMP_LTZ |

## SAP BAPI data type mapping

| SAP BAPI | OutSystems data type |
| --- | --- |
| SSTRING<br/>STRING<br/>CHAR<br/>LANG<br/>UNIT<br/>NUMC<br/>DEC (Any, >8)<br/>DEC (>28, Any)<br/>CURR (Any, >8)<br/>CURR (>28, Any)<br/>QUAN (Any, >8)<br/>QUAN (>28, Any)<br/>CLNT<br/>CUKY <br/>LCHR<br/>LRAW<br/>FLTP<br/>RAW<br/>RAWSTRING<br/>GEOM_EWKB | Text |
| INT1<br/>INT2<br/>INT4<br/>ACCP<br/>PREC<br/>DEC (1-9, 0)<br/>CURR (1-9, 0)<br/>QUAN (1-9, 0)<br/>NUMC | Integer |
| DEC (10-18, 0)<br/>CURR (10-18, 0)<br/>QUAN (10-18, 0)<br/>NUMC | Long Integer |
| DEC (19-28, 0-8)<br/>DEC (1-18, 1-8)<br/>CURR (19-28, 0-8)<br/>CURR (1-18, 1-8)<br/>QUAN (19-28, 0-8)<br/>QUAN (1-18, 1-8) | Decimal |
| DATN<br/>DATS | Date |
| TIMN<br/>TIMS | Time |
| INT8<br/>DECFLOAT16<br/>DECFLOAT3<br/>UTCLONG | Currently not supported and won't appear in ODC Portal. |
| Other data types | No official support. Attributes may not appear in the ODC Portal or may exhibit unexpected behavior. |

## Salesforce custom columns mapping {#salesforce-custom-columns-mapping}

Although Salesforce supports multiple data types in the built-in tables, the following mapping are for the custom columns:

| Type in SQL queries | OutSystems data type | Salesforce data type |
| --- | --- | --- |
| BOOLEAN | Boolean | BOOLEAN (must have a default value) |
| FLOAT<br/>REAL | Text | TINYINT<br/>SMALLINT<br/>INT<br/>BIGINT<br/>FLOAT<br/>DECIMAL<br/>DOUBLE<br/>NUMERIC |
| VARCHAR | Text | BINARY<br/>BIT<br/>UUID<br/>VARCHAR |
| DATE | Date | DATE |
| TIME | Text | TIME |
| TIMESTAMP | Timestamp | TIMESTAMP |

## Snowflake data type mapping

The Snowflake timestamp with timezone data type (TIMESTAMP_TZ) is mapped to Text in ODC.
Values are returned in the format `yyyy-MM-dd HH:mm:ss.SSS ZZ` (e.g. `2020-03-12 01:02:03.123 +0200`).
