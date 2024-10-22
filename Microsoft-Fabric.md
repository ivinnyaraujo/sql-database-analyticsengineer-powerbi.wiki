Microsoft Fabric is a comprehensive end-to-end solution for data integration, analytics, and management. It seamlessly combines data engineering, data warehousing, and real-time analytics into a single platform. With its robust tools, organisations can effectively manage the entire data lifecycle and derive valuable insights for informed decision-making. Below is a summary of key highlights for working with Microsoft Fabric.

# Unlocking the Power of Unified Data Access

## Creating Shortcuts in a Lakehouse

Creating shortcuts to consolidate data from multiple sources into a single lakehouse within Microsoft Fabric can significantly enhance data management and analytics. By utilizing shortcuts, organizations can seamlessly pull data from various sources—such as on-premises databases, cloud storage, and third-party applications—into a unified lakehouse environment. This approach not only simplifies data access but also eliminates the need for data duplication, saving storage costs and reducing maintenance complexities.

The advantages of using shortcuts in a lakehouse include improved data consistency and real-time access to updated information. Since these shortcuts reference the original data sources, any changes are immediately reflected in the lakehouse, ensuring analytics are based on the latest data. This integration facilitates collaboration across teams and enhances analytical capabilities within Microsoft Fabric, driving greater business value.

See below a video on how to create a shortcut to a table in a Fabric warehouse into the lakehouse. This allows us to later on query the data using SQL analytics endpoint.

https://github.com/user-attachments/assets/f8445d54-fddd-4286-9da5-f0bfbf84fccb

# Monitoring Capacity Metrics

## Capacity Metrics

In Microsoft Fabric, the type of license acquired dictates the capacity accessible to your organization, which serves as a resource pool for utilizing Fabric’s functionalities. The expenses associated with Fabric usage are based on **capacity units (CUs)**, with each action taken within the Fabric environment consuming a specific number of CUs, leading to billing for your organization. Therefore, it's essential to track capacity usage to effectively manage and anticipate costs.

In the context of data warehouse operations, **CUs are largely consumed during data read and write processes**. As a result, `the cost of your Fabric analytics solution is significantly influenced by queries run in the data warehouse` and the related file operations with OneLake storage.

Microsoft Fabric Capacity Metrics app is an app that an administrator can install in a Fabric environment and use to monitor capacity utilization.

![image](https://github.com/user-attachments/assets/6bc6098e-261f-4859-84f0-165d91ab1842)

## Monitor Current Activity

You can retrieve detailed information about current activities in the data warehouse by querying the dm_exec-* DMVs. For instance, using the query below returns details about the active requests in the database, ordered by the duration for which they have been executed. This can help identify long-running queries that can be optimised.


```sql
SELECT 
    sessions.session_id, 
    sessions.login_name,
    connections.client_net_address,
    requests.command, 
    requests.start_time, 
    requests.total_elapsed_time
FROM 
    sys.dm_exec_connections AS connections
INNER JOIN 
    sys.dm_exec_sessions AS sessions
    ON connections.session_id = sessions.session_id
INNER JOIN 
    sys.dm_exec_requests AS requests
    ON requests.session_id = sessions.session_id
WHERE 
    requests.status = 'running'
    AND requests.database_id = DB_ID()
ORDER BY 
    requests.total_elapsed_time DESC;
```

Microsoft Fabric data warehouses feature a query insights capability that provides historical data on executed queries. This enables users to pinpoint frequently used or long-running queries, facilitating performance analysis and optimization. The relevant information is stored in the views listed below:

* **queryinsights.exec_requests_history**: Details of each completed SQL query.
* **queryinsights.long_running_queries**: Details of query execution time.
* **queryinsights.frequently_run_queries:** Details of frequently run queries.

![image](https://github.com/user-attachments/assets/01defd62-5e6c-40d3-8a9c-42cb78a2c5ca)

> Retrieve queries that were run in the previous hour
```sql
SELECT start_time, login_name, command
FROM queryinsights.exec_requests_history 
WHERE start_time >= DATEADD(MINUTE, -60, GETUTCDATE())
```

> The query below returns details of successful and failed runs for frequently run commands.

```sql
SELECT last_run_command, number_of_runs, number_of_successful_runs, number_of_failed_runs
FROM queryinsights.frequently_run_queries
ORDER BY number_of_runs DESC;
```

> Check commonly used queries

```sql
SELECT last_run_command, number_of_runs, number_of_successful_runs, number_of_failed_runs
FROM queryinsights.frequently_run_queries
ORDER BY number_of_runs DESC;
```

# Data Warehouse Security Best Practices

## Dynamic Data Masking (DDM)

It is a security feature that limits data exposure to nonprivileged users by obscuring sensitive information in real time. The data is not changed in the data source, instead, the masking rules are applied to the query results for nonprivileged users to only see a masked version of the data.

DDM should be integrated into the company’s data security strategy, which involves effectively managing object-level security through SQL granular permissions and following the principle of least privilege.

![image](https://github.com/user-attachments/assets/404f1362-bf9e-432f-873d-d68a4571de04)

```sql
-- For Email
ALTER TABLE Customers
ALTER COLUMN Email ADD MASKED WITH (FUNCTION = 'email()');

-- For PhoneNumber
ALTER TABLE Customers
ALTER COLUMN PhoneNumber ADD MASKED WITH (FUNCTION = 'partial(3,"XXX-XXX-",4)');

-- For CreditCardNumber
ALTER TABLE Customers
ALTER COLUMN CreditCardNumber ADD MASKED WITH (FUNCTION = 'partial(4,"XXXX-XXXX-XXXX-",4)');
```

**Before**
```sql
CustomerName: John Doe
Email: johndoe@contoso.com
PhoneNumber: 123-456-7890
CreditCardNumber: 1234-5678-9012-3456
```

**After**
```sql
CustomerName: John Doe
Email: j*****@contoso.com
PhoneNumber: XXX-XXX-7890
CreditCardNumber: XXXX-XXXX-XXXX-3456
```

## Row-level Security

Row-Level Security (RLS) is a feature that enables precise control over access to specific rows in a table based on group membership or execution context.

For instance, in a financial application, RLS can ensure that users only have access to transaction records relevant to their own accounts. This allows each user to manage their transactions independently while safeguarding the privacy of other users' financial information.

RLS is enforced exclusively for users granted access to the data warehouse. If users have broader access to the entire lakehouse, RLS will not be applicable.

[![Watch the video](https://img.youtube.com/vi/_gcPNOyrGgc/0.jpg)](https://www.youtube.com/watch?v=_gcPNOyrGgc)

RLS in Power BI allows for the restriction of data access for specific users. Filters can be applied to limit access at the row level, and these filters can be configured within defined roles. In Power BI service, users with access to a workspace can also access the semantic models within that workspace. RLS restricts data access solely for users with Viewer permissions and does not apply to Admins, Members, or Contributors.

## Column-level Security (CLS)

Enables limiting access to specific columns to safeguard sensitive information, offering detailed control over who can view particular data elements, thereby enhancing the overall security of the data warehouse.

In the healthcare sector, column-level security (CLS) can be applied to a table like _Patients_, which includes sensitive columns such as _MedicalHistory_. In compliance with privacy regulations, this information should only be accessible to authorised medical staff, such as doctors and nurses.

# Understand scalability in Power BI 

## Importance of Scalable Models

Scalable data models are essential for managing large datasets effectively, particularly in enterprise environments. This involves creating models that can grow alongside data volume while maintaining performance. Key aspects of scalability include:

* Flexibility to accommodate changes
* Capacity to handle increasing data volume
* Reduced complexity for easier management

It’s essential to carry out as much data preparation as possible before the data reaches Power BI. Transforming data at the source ensures consistency for all solutions built on that data and reduces the processing needed in Power BI.

Scalability and effective management of large datasets in Power BI are entirely achievable. By employing the right model framework, constructing a robust data model, and leveraging Power BI Premium features like large dataset storage, high-performance enterprise reporting can be enabled within the platform.

## The Power of Fact and Dimensional Models

**Fact** and **dimension** tables are key components of data modelling in Power BI. Fact tables store quantitative data, such as sales amounts or transaction counts, while dimension tables contain descriptive attributes that provide context to the facts, such as product names, dates, and customer information. The **_star schema_** arranges these tables in a way that resembles a star, with fact tables at the centre and dimension tables surrounding them. In contrast, the **_snowflake schema_** normalises dimension tables into additional related tables, creating a more complex structure but helping reducing data redundancy.

### Avoiding wide tables in Power BI is important for several reasons:

* Performance: Wide tables can slow down query performance and increase the load time of reports. Power BI handles narrower tables more efficiently, enabling quicker data processing.

* Manageability: Wide tables with many columns can become cumbersome to manage, making it harder to understand relationships and perform data transformations. Narrower tables promote clarity and organisation.

* Storage Efficiency: Wide tables often require more storage space, which can lead to increased costs and inefficiencies. Using narrower tables optimises storage use.

* Scalability: As data grows, wide tables may become unmanageable. A star schema with fact and dimension tables allows for easier scaling and adaptation to changing data needs.

### Advantages of Using Fact and Dimension Tables:

* Data Organisation: Fact tables store quantitative data (e.g., sales figures), while dimension tables contain descriptive attributes (e.g., product names, dates). This separation helps maintain a clean and logical structure.

* Improved Query Performance: Using a star schema with fact and dimension tables can significantly enhance query performance. Aggregating data in fact tables and using dimensions for filtering reduces the complexity of queries.

* Simplified Reporting: With a clear distinction between facts and dimensions, creating reports becomes easier, allowing users to analyse data more intuitively.

* Flexibility and Scalability: The star schema design allows for easy addition of new dimensions or facts without overhauling the entire model, making it more adaptable to business changes.

* Enhanced Data Integrity: Dimension tables help ensure consistent and accurate data representation across the model, reducing redundancy and potential errors.

## Configure Large Datasets in Power BI

* Power BI datasets uses a highly compressed, in-memory cache for optimised query performance, often necessitating Power BI Premium for enterprise deployment.
* When the large dataset storage format is enabled, dataset sizes are only limited by the capacity size or a maximum set by the administrator, unlike Power BI Premium, which is limited to 10 GB after compression if a large dataset storage format isn't enabled.

![image](https://github.com/user-attachments/assets/0f3b917f-5d34-4576-b984-afd6fc9d1364)

* Enabling the large dataset format enhances user interactivity and allows data to grow beyond the 10-GB limit, while also improving XMLA write operation performance, even for smaller datasets.

# Source: 
* [Implement a data warehouse with Microsoft Fabric](https://learn.microsoft.com/en-us/training/paths/work-with-data-warehouses-using-microsoft-fabric/)
* [Dynamic Data Masking](https://learn.microsoft.com/en-us/training/modules/secure-data-warehouse-in-microsoft-fabric/2-explore-dynamic-data-masking)
* [Row-level Security](https://learn.microsoft.com/en-us/training/modules/secure-data-warehouse-in-microsoft-fabric/3-implement-row-level-security)
* [Row-level security (RLS) with Power BI](https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security)
* [Secure a Microsoft Fabric data warehouse](https://microsoftlearning.github.io/mslearn-fabric/Instructions/Labs/06d-secure-data-warehouse.html)
* [Configure large datasets](https://learn.microsoft.com/en-us/training/modules/understand-scalability-power-bi/4-configure-large-datasets)
