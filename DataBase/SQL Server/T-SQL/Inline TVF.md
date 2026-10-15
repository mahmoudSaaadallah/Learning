Absolutely. I’ll act as your senior SQL Server mentor, focusing on **Inline Table-Valued Functions (Inline TVFs or iTVFs)** with practical examples, real-world use cases, and performance considerations.

# Inline TVF in SQL Server

An **Inline Table-Valued Function** is a reusable function that accepts parameters and returns the result of **one `SELECT` statement** as a table.

Think of it as a **parameterized, reusable query**: unlike a view, it can accept parameters; unlike a stored procedure, its result can be joined and composed directly inside another query.

## Basic syntax

```sql
CREATE OR ALTER FUNCTION schema.FunctionName
(
    @Parameter1 DataType
)
RETURNS TABLE
AS
RETURN
(
    SELECT ...
);
```

There is no `BEGIN ... END` block. The `SELECT` inside `RETURN` defines the table the function returns.

## Real-world example: retrieve a customer’s orders within a date range

Suppose your application has a sales table:

```text
SalesOrderHeader
----------------
SalesOrderID
CustomerID
OrderDate
TotalDue
```

Create a function that returns a customer’s orders for a **half-open date range**: including the start date, but excluding the end date.

```sql
CREATE OR ALTER FUNCTION dbo.ufn_CustomerOrders
(
    @CustomerID   int,
    @FromDate     date,
    @ToDateExclusive date
)
RETURNS TABLE
AS
RETURN
(
    SELECT
        soh.SalesOrderID,
        soh.CustomerID,
        soh.OrderDate,
        soh.TotalDue
    FROM dbo.SalesOrderHeader AS soh
    WHERE soh.CustomerID = @CustomerID
      AND soh.OrderDate >= @FromDate
      AND soh.OrderDate <  @ToDateExclusive
);
```

Use it like a table:

```sql
SELECT
    o.SalesOrderID,
    o.OrderDate,
    o.TotalDue
FROM dbo.ufn_CustomerOrders(42, '2026-01-01', '2026-02-01') AS o
ORDER BY o.OrderDate;
```

This returns orders for customer `42` from January 1 up to—but not including—February 1.

### Why use an exclusive end date?

If `OrderDate` is a `datetime` or `datetime2` column, checking:

```sql
OrderDate <= '2026-01-31'
```

can accidentally exclude rows later in the day on January 31, depending on how the date is interpreted. The half-open range avoids that problem:

```sql
OrderDate >= '2026-01-01'
AND OrderDate < '2026-02-01'
```

It’s a dependable pattern for date and time filtering.

## Using an Inline TVF with `APPLY`

Because the function returns a table, you can use it with `CROSS APPLY` to retrieve orders for each customer:

```sql
SELECT
    c.CustomerID,
    o.SalesOrderID,
    o.OrderDate,
    o.TotalDue
FROM dbo.Customer AS c
CROSS APPLY dbo.ufn_CustomerOrders
(
    c.CustomerID,
    '2026-01-01',
    '2026-02-01'
) AS o;
```

`CROSS APPLY` returns customers that have matching orders. Use `OUTER APPLY` if you also want customers with no matching orders:

```sql
SELECT
    c.CustomerID,
    o.SalesOrderID,
    o.OrderDate,
    o.TotalDue
FROM dbo.Customer AS c
OUTER APPLY dbo.ufn_CustomerOrders
(
    c.CustomerID,
    '2026-01-01',
    '2026-02-01'
) AS o;
```

In that version, a customer without a matching order remains in the result, with `NULL` values for the order columns.

## Why Inline TVFs are often performant

A key senior-level point: SQL Server can generally **expand an Inline TVF into the calling query**. The optimizer can reason about the function’s underlying `SELECT` together with the rest of the query.

That means the function is not necessarily a separately executed “black box.” SQL Server can often optimize the combined query, considering its joins and filters together.

This is one reason Inline TVFs are often preferable to **Multi-Statement TVFs (MSTVFs)** for read queries.

### Inline TVF vs. Multi-Statement TVF

| Feature | Inline TVF | Multi-Statement TVF |
|---|---|---|
| Definition | One `SELECT` | Multiple statements populate a return table |
| Return type | Result of the query | Explicit table variable |
| Optimizer visibility | Usually strong; query can be expanded | Traditionally more limited |
| Best fit | Composable query logic | Logic that genuinely requires multiple steps |

SQL Server has improved MSTVF optimization in newer versions, including interleaved execution in supported scenarios. But that does not make the two function types equivalent: an iTVF still gives the optimizer a direct view of the query expression.

## Indexing the example

The function itself does not create an index. Index the underlying tables to support its filters.

For the example, a reasonable starting point might be:

```sql
CREATE INDEX IX_SalesOrderHeader_CustomerID_OrderDate
ON dbo.SalesOrderHeader (CustomerID, OrderDate)
INCLUDE (SalesOrderID, TotalDue);
```

The leading columns match the function’s filtering pattern:

```sql
CustomerID = ...
OrderDate >= ...
OrderDate < ...
```

The best index depends on your workload, table size, selectivity, and other queries—validate with actual execution plans and workload measurements.

## Senior-level considerations

- **Keep filters sargable.** Avoid applying a function to the filtered column:

  ```sql
  -- Often makes index use harder
  WHERE CAST(soh.OrderDate AS date) = @SomeDate
  ```

  Prefer a range:

  ```sql
  WHERE soh.OrderDate >= @SomeDate
    AND soh.OrderDate < DATEADD(day, 1, @SomeDate)
  ```

- **Treat an iTVF like reusable query logic, not cached data.** It does not store its results; the query runs against the underlying tables when called.
- **Don’t assume `APPLY` is automatically cheap.** It is a useful way to express a correlated query, but applying a function across a very large outer result can still involve substantial work. Check the actual plan and row counts.
- **Use clear parameter names and types.** Match parameter types to the underlying columns where possible to avoid implicit conversions.
- **Keep business logic focused.** An iTVF is useful for a reusable relational query, such as “orders eligible for review” or “active subscriptions for this account.” It is not intended for procedural workflows.

**In short:** use an Inline TVF when you want a parameterized, reusable table expression that can participate naturally in joins, filters, and `APPLY`. Its single-query design often lets SQL Server optimize it more effectively than a multi-statement table-valued function.