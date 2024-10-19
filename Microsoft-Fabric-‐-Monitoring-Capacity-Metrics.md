In Microsoft Fabric, the type of license acquired dictates the capacity accessible to your organization, which serves as a resource pool for utilizing Fabric’s functionalities. The expenses associated with Fabric usage are based on **capacity units (CUs)**, with each action taken within the Fabric environment consuming a specific number of CUs, leading to billing for your organization. Therefore, it's essential to track capacity usage to effectively manage and anticipate costs.

In the context of data warehouse operations, **CUs are largely consumed during data read and write processes**. As a result, `the cost of your Fabric analytics solution is significantly influenced by queries run in the data warehouse` and the related file operations with OneLake storage.

#  Capacity Metrics

Microsoft Fabric Capacity Metrics app is an app that an administrator can install in a Fabric environment and use to monitor capacity utilization.

![image](https://github.com/user-attachments/assets/6bc6098e-261f-4859-84f0-165d91ab1842)

# Monitor Current Activity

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



Source: [Implement a data warehouse with Microsoft Fabric](https://learn.microsoft.com/en-us/training/paths/work-with-data-warehouses-using-microsoft-fabric/)

