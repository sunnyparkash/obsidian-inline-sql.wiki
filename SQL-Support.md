# SQL Support

MongoDB and SQL Server use different execution paths. This page describes what each adapter accepts today. This is not full SQL compatibility; unsupported queries should fail rather than run partially. Only one read-only statement is accepted per block.

## MongoDB SQL subset

MongoDB queries are parsed as SQL and compiled into aggregation pipelines. One collection is queried at a time, except for the supported simple inner join.

| Feature | Status | Details |
| --- | --- | --- |
| `SELECT *`, scalar field projection | Supported | One collection. Use explicit fields for predictable output. |
| `WHERE` | Supported | Scalar comparisons, `AND`, `OR`, `NOT`, `LIKE`, `NOT LIKE`, `IS NULL`, and `IS NOT NULL`. |
| Ordering and paging | Supported | `ORDER BY`, `LIMIT`, and `OFFSET`. A configured maximum is enforced in the pipeline. |
| `INNER JOIN` | Limited | One join between two collections; one qualified equality in `ON`. `LEFT`, `RIGHT`, `FULL`, and `CROSS` joins are not supported. |
| Aliases | Limited | Projection aliases work. Qualified joined fields without `AS` are output with names such as `r_code`. |
| Aggregates, `GROUP BY`, `DISTINCT` | Not supported | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, and `DISTINCT` are not implemented. |
| Expressions | Not supported | Arithmetic and `CASE` expressions are not implemented. |
| Other statements | Rejected | Writes, DDL, multiple statements, CTEs, subqueries, `UNION`, and window functions. |

### MongoDB join example

```sql
SELECT r.code AS roleCode, t.code AS tenantCode
FROM roletypes r
INNER JOIN tenants t ON r.tenant = t._id;
```

This compiles to `$lookup` and `$unwind`. Both join keys must be qualified. MongoDB values keep their BSON types; a quoted ObjectId is a string and is not automatically converted to an ObjectId.

## SQL Server

SQL Server receives native T-SQL after parsing and read-only validation. The plugin inserts or clamps a row cap before dispatch, so queries without an explicit cap are still bounded.

- One `SELECT` statement per block.
- Standard SQL Server `SELECT` features, joins, expressions, and aggregates are passed through as native T-SQL when accepted by the parser.
- CTEs are currently rejected by the read-only validator.
- Numeric `TOP` and `OFFSET … FETCH NEXT` are supported. `TOP PERCENT` and `OFFSET` without `FETCH` are rejected.
- Writes, `SELECT INTO`, DDL, and multiple statements are rejected.
- Use SQL Server syntax. For example, use `TOP` rather than MongoDB's `LIMIT`.

## Database and block selection

Connection priority: block `connection=`, note frontmatter `sqlConnection`, then the plugin default connection. Database priority: block `db=`, then connection default database.

````markdown
```sql connection=reporting db=Sales maxRows=250 timeout=20
SELECT TOP (50) OrderId, Amount
FROM dbo.Orders
ORDER BY OrderDate DESC;
```
````

## Data and type semantics

MongoDB is document-based rather than relational. Nested fields use dot notation. Arrays and BSON values are displayed using their driver representation; ObjectId, Decimal128, Long, Binary, and dates do not yet have specialized display formatting. SQL `NULL` and missing MongoDB fields are not equivalent in every query case.

SQL Server result values use the driver's JavaScript representations. Large numeric values and binary values may need a future type-specific renderer.
