
Storing geospatial data in a geometry table can be advantageous for organisations or individuals requiring the following:

* **Complex Analysis**: The ability to conduct sophisticated geospatial analyses and queries, particularly those that integrate geospatial data with non-spatial data.
* **Data Integration**: The need to seamlessly incorporate geospatial data with other data types in a relational database. A SQL geometry table is ideal for organisations that must correlate data from various sources.
* **Security**: The requirement for stringent data security measures and fine-grained access control.
* **Scalability**: The anticipation of data growth and the necessity for scalability.
* **Web Integration**: Plans to expose data through web services or APIs, important for organisations aiming to enhance their online presence and offer location-based services.
* **Version Control**: The importance of maintaining a version history and audit trails for changes made to the data.
* **Data Quality**: A commitment to ensuring data quality and enforcing consistency standards.
* **Enterprise-Level Management**: The need for centralised data management, regardless of the organisation’s size.
* **SQL Spatial Features**: Utilising SQL Server's spatial features allows for advanced geospatial functions, such as distance calculations, spatial indexing, and geographic information system (GIS) capabilities, enhancing the overall analysis and management of geospatial data.



In this article I will show you how you can create a geometry table in Microsoft SQL Server and how you can populate this dataset with a simple workflow using FME Form. If you want to know a bit more about SQL Spatial 101, I recommend you to read this article [here](https://www.red-gate.com/simple-talk/databases/sql-server/t-sql-programming-sql-server/introduction-sql-server-spatial-data/).

## Create Geometry Table at Microsoft SQL Server

The first step is to create the geometry table. The code below was used for this step. Note that a spatial index was created because it improves query performance, reduces resource consumption, and enables efficient spatial operations and joins (this is particularly true to large datasets).

```sql
--- Create a geometry table to store spatial data in SQL management studio.
--- This query has 'id' field as the primary key
--- 'geom' field has an index to optimise data retrieval
--- Coordinate System for this example is NZTM (SRID = 2193)
--- Change coordinate system and bounding box when applicable
--- Bounding Box needs to be added. Otherwise, an error might occur when creating the spatial index.

-- Check if the table exists and drop it if it does
IF OBJECT_ID('Training_dbo.spatial_3waters', 'U') IS NOT NULL
    DROP TABLE [Training_dbo].[dbo].[spatial_3waters];

-- Create the spatial_3waters table in the Training_dbo schema with NZTM coordinate system
CREATE TABLE [Training_dbo].[dbo].[spatial_3waters]
(
    id INT,
    name VARCHAR(50),
    type VARCHAR(50),
    status VARCHAR(50),
    sap VARCHAR(80),
    wkt VARCHAR(MAX),
    geom GEOMETRY,

    CONSTRAINT PK_id_spatial3waters PRIMARY KEY (id)
);

-- Set the coordinate system to NZTM (SRID 2193)
DECLARE @nztm_srid INT = 2193;
UPDATE [Training_dbo].[dbo].[spatial_3waters]
SET geom = geometry::STGeomFromText(geom.STAsText(), @nztm_srid);

-- Create a spatial index on the geom column with the specified name
CREATE SPATIAL INDEX SI_geo_spatial3waters
ON Training_dbo.spatial_3waters (geom) USING GEOMETRY_AUTO_GRID
WITH (BOUNDING_BOX = (1100000, 4700000, 3250000, 6200000));
```

The geometry data type in SQL represents spatial data, allowing storage and manipulation of geometric shapes like points, lines, and polygons for applications involving mapping, geographic information systems (GIS), and spatial analysis.

The geometry values come from WKT (Well-Known Text), which is basically the way that computer systems talk about and represent geometric shapes and location info in a form that's easy for humans to read and use, often in GIS and databases.

This is how the geometry table will look like once it is populated:
![image](https://github.com/ivinnyaraujo/SQL/assets/93143603/a1caafe4-91b2-45f6-81b5-33add8b08e68)
![image](https://github.com/ivinnyaraujo/SQL/assets/93143603/b88aaccd-1557-4f51-b861-e82b049fcd1c)


## Create FME Pipeline to Extract WKT Values and Populate SQL Geometry Table

The WKT geometry is extracted in FME using the _GeometryExtractor_ transformer. Make sure to select _OCG Well Known Text_ in the _Geometry Encoding_ parameter. Using _Microsoft SQL Server Spatial_ Writer, we will insert the dataset to the existing table in SQL Server. See workflow below and available [here](https://github.com/ivinnyaraujo/FME/blob/main/Extracting%20geospatial%20data%20from%20a%20FGDB%20to%20a%20SQL%20Server%20geometry%20table_github.fmwt).

![image](https://github.com/ivinnyaraujo/SQL/assets/93143603/892eecb6-d76f-4e05-9891-dd6c81a87538)

>_Before writing to SQL Server, ensure that the geometries comply with the standards set by the Open Geospatial Consortium (OGC). For more information, click [here](https://github.com/ivinnyaraujo/sql/wiki/Ensuring-SQL-Spatial-Compatibility:-Managing-Non%E2%80%90OGC-Geometries-in-ETL-Processes-with-FME-Form). Otherwise, these features will not be accepted by SQL Spatial._
