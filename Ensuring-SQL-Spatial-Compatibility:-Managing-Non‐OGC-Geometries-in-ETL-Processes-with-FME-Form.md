SQL Spatial accepts only geometries defined by the _Open Geospatial Consortium (OGC)_ standard (see types below). For other geometry types, if no OGC geometry "conversion" is in place, it will be unable to export geometry to OGC WKB. 

![image](https://github.com/ivinnyaraujo/coding/assets/93143603/68269723-cd48-4c9b-8333-9553f2961020)
>_Know more: [Spatial Types - geometry (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/spatial-geometry/spatial-types-geometry-transact-sql?view=sql-server-ver16) & [OGC Methods on Geometry Instances](https://learn.microsoft.com/en-us/sql/t-sql/spatial-geometry/ogc-methods-on-geometry-instances?view=sql-server-ver16)._

If creating an ETL process from multiple GIS layers (that might contain more complex geometries) to feed a SQL Spatial table, a geometry filter needs to be applied to check if non-OGC geometries are in place.

![image](https://github.com/ivinnyaraujo/coding/assets/93143603/9f5b06ae-c575-4105-95b9-821f09bf6e22)
>_Path geometry is a non-OGC geometry type and, thus, not accepted by SQL Spatial standards._

If non-OGC geometries are in place, when creating an ETL using FME Form, a **_Geometry Refiner_** transformer can be used to convert it to OGC standards. This will guarantee that the output will contain only geometries accepted by SQL spatial.

![image](https://github.com/ivinnyaraujo/coding/assets/93143603/9db36fc9-e976-4870-ab8c-98a0d5c8b3e7)
>_Performs refinements on features geometry. Click [here](https://docs.safe.com/fme/html/FME-Form-Documentation/FME-Transformers/Transformers/geometryrefiner.htm) to know more._
