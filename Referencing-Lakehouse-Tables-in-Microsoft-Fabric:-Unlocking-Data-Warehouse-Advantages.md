In Microsoft Fabric, when working with a data warehouse and a lakehouse, you can refer to a table in the lakehouse without duplicating data by creating a view or a reference in your data warehouse. Here’s how you can do that:

## Steps to Reference a Lakehouse Table in a Data Warehouse

### Create a Synapse SQL View

Use a Synapse SQL view in your data warehouse that references the lakehouse table. This allows you to create a virtual table that pulls data from the lakehouse without duplicating it.

**Example SQL syntax to create a view:**
```sql
CREATE VIEW YourViewName AS
SELECT *
FROM OPENROWSET(
    BULK 'path/to/your/lakehouse/table',
    FORMAT = 'PARQUET' -- or 'CSV', 'ORC', etc. based on your data format
) AS lakehouse_table;

```

### Use External Tables

You can also define an external table that points directly to the lakehouse data. This is useful for accessing data in a lakehouse without moving it into the data warehouse.

**Example SQL syntax to create an external table:**
```sql
CREATE EXTERNAL TABLE YourExternalTableName (
    Column1 DataType,
    Column2 DataType,
    ...
)
WITH (
    LOCATION = 'path/to/your/lakehouse/table',
    DATA_SOURCE = YourDataSource, -- this should be defined beforehand
    FILE_FORMAT = YourFileFormat -- specify the format like Parquet or CSV
);
```

### Querying the Data

Once you have created a view or an external table, you can query it just like any other table in your data warehouse.

**Example query:**
```sql
SELECT * FROM YourViewName; -- or YourExternalTableName
```

## Benefits

- **No Data Duplication**: By referencing the lakehouse table through views or external tables, you avoid duplicating data, which saves storage and keeps data consistent.
- **Real-Time Access**: Changes made in the lakehouse are immediately reflected in your data warehouse queries.
- **Seamless Integration**: You can combine lakehouse data with other data sources in your data warehouse for analytics.

By using views or external tables in your Microsoft Fabric environment, you can effectively manage and utilize data across the lakehouse and data warehouse without unnecessary duplication.



