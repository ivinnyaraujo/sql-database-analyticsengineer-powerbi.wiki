In Power BI, it's common to perform calculations based on dates, such as analysing performance across months, quarters, or financial years. While Power BI can automatically detect date fields, there are times when additional steps are needed to ensure the data aligns with organisational requirements.

For instance, let's consider an operations team monitoring logistics performance. You might have several tables, such as Deliveries, Inventory, and Maintenance, each with its own date fields like _DeliveryDate_, _StockCheckDate_, or _ServiceDate_. If you're asked to produce a report showing delivery volumes and maintenance activities by month and year, relying on separate date columns can complicate the analysis.

The best practice is creating a central calendar table to which all relevant tables can link. This allows for consistent and accurate time-based reporting across the entire model.

You can create a shared a calendar table using:

* Source data
* DAX (Data Analysis Expressions)
* Power Query

# Source Data
In some cases, the source database or data warehouse may already include a well-structured date table. These tables often contain useful attributes such as:

* Public holidays
* Calendar vs. financial year breakdowns
* Weekday VS. weekend

If such a table exists, it’s best to use it directly in Power BI semantic models to ensure consistency across the organisation’s reports. However, if no such table is available, you can create one yourself. Below are examples for both Azure SQL Database and Microsoft Fabric, tailored for New Zealand, including public holidays and weekend logic.

## Creating a Date Table in Azure SQL
This example creates a dynamic date table covering a rolling 8-year window: 4 full years in the past, the current year, and 3 years into the future. It is recommended to refresh this table annually and index the Date column for better performance.

<details>
<summary><strong> Click to expand: SQL Query to Create NZ Date Table</strong></summary>

```sql
-- Author: Ivy Araujo
-- Creates a DateTable for use in PBI Semantic Models. It includes calendar, fiscal, and offset values,
-- along with dynamic calculation of New Zealand public holidays based on known patterns.
-- This table spans from four years before today to three years after today.
-- The weekday logic assumes DATEFIRST = 1 (Monday = 1, Sunday = 7).
-- Public holiday calculations are simplified and do not include regional holidays (e.g., Provincial Anniversary Days).
-- Schedule this script to refresh annually

-- Create Date Dimension Table
CREATE TABLE dbo.DateTable (
    Date DATE PRIMARY KEY,
    Year INT,
    StartOfYear DATE,
    EndOfYear DATE,
    YearMonthNumber INT,
    YearMonthName NVARCHAR(20),
    Month INT,
    StartOfMonth DATE,
    EndOfMonth DATE,
    DaysInMonth INT,
    MonthName NVARCHAR(20),
    MonthNameShort NVARCHAR(10),
    StartOfFortnight DATE,
    EndOfFortnight DATE,
    WeekOfYear INT,
    WeekOfMonth INT,
    StartOfWeek DATE,
    EndOfWeek DATE,
    Day INT,
    DayName NVARCHAR(20),
    DayNameShort NVARCHAR(10),
    DayOfWeek INT,
    DayOfYear INT,
    FiscalYear INT,
    FiscalQuarter INT,
    FiscalMonth INT,
    DayOffset INT,
    WeekOffset INT,
    FortnightOffset INT,
    MonthOffset INT,
    YearOffset INT,
    IsWeekend BIT,
    IsPublicHoliday BIT
);

-- Define Date Range
DECLARE @StartDate DATE = DATEADD(YEAR, -4, DATEFROMPARTS(YEAR(GETDATE()), 1, 1));
DECLARE @EndDate DATE = DATEADD(YEAR, 3, DATEFROMPARTS(YEAR(GETDATE()), 12, 31));

-- Create table for dynamic NZ Public Holidays (rules-based for key holidays)
DECLARE @PublicHolidays TABLE (HolidayDate DATE);

-- Populate public holidays from @StartDate to @EndDate
DECLARE @Year INT = YEAR(@StartDate);

WHILE @Year <= YEAR(@EndDate)
BEGIN
    INSERT INTO @PublicHolidays
    SELECT HolidayDate FROM (
        SELECT DATEFROMPARTS(@Year, 1, 1) AS HolidayDate UNION ALL -- New Year's Day
        SELECT DATEFROMPARTS(@Year, 1, 2) AS HolidayDate UNION ALL -- Day after New Year's
        SELECT DATEFROMPARTS(@Year, 2, 6) AS HolidayDate UNION ALL -- Waitangi Day
        SELECT DATEFROMPARTS(@Year, 4, 25) AS HolidayDate UNION ALL -- ANZAC Day
        SELECT DATEADD(DAY, (8 - DATEPART(WEEKDAY, DATEFROMPARTS(@Year, 6, 1))) % 7, DATEFROMPARTS(@Year, 6, 1)) AS HolidayDate UNION ALL -- Queen's Birthday (1st Monday in June)
        SELECT DATEADD(DAY, ((8 - DATEPART(WEEKDAY, DATEFROMPARTS(@Year, 10, 1))) % 7) + 21, DATEFROMPARTS(@Year, 10, 1)) AS HolidayDate UNION ALL -- Labour Day (4th Monday in October)
        SELECT DATEFROMPARTS(@Year, 12, 25) AS HolidayDate UNION ALL -- Christmas
        SELECT DATEFROMPARTS(@Year, 12, 26) AS HolidayDate -- Boxing Day
    ) AS Holidays;

    -- Good Friday and Easter Monday
    DECLARE @a INT = @Year % 19;
    DECLARE @b INT = FLOOR(@Year / 100);
    DECLARE @c INT = @Year % 100;
    DECLARE @d INT = FLOOR(@b / 4);
    DECLARE @e INT = @b % 4;
    DECLARE @f INT = FLOOR((@b + 8) / 25);
    DECLARE @g INT = FLOOR((@b - @f + 1) / 3);
    DECLARE @h INT = (19 * @a + @b - @d - @g + 15) % 30;
    DECLARE @i INT = FLOOR(@c / 4);
    DECLARE @k INT = @c % 4;
    DECLARE @l INT = (32 + 2 * @e + 2 * @i - @h - @k) % 7;
    DECLARE @m INT = FLOOR((@a + 11 * @h + 22 * @l) / 451);
    DECLARE @month INT = FLOOR((@h + @l - 7 * @m + 114) / 31);
    DECLARE @day INT = ((@h + @l - 7 * @m + 114) % 31) + 1;

    DECLARE @EasterSunday DATE = DATEFROMPARTS(@Year, @month, @day);
    DECLARE @GoodFriday DATE = DATEADD(DAY, -2, @EasterSunday);
    DECLARE @EasterMonday DATE = DATEADD(DAY, 1, @EasterSunday);

    INSERT INTO @PublicHolidays (HolidayDate)
    VALUES (@GoodFriday), (@EasterMonday);

    SET @Year += 1;
END

-- Insert Data into DateTable
DECLARE @CurrentDate DATE = @StartDate;

WHILE @CurrentDate <= @EndDate
BEGIN
    INSERT INTO dbo.DateTable
    SELECT 
        @CurrentDate,
        YEAR(@CurrentDate),
        DATEFROMPARTS(YEAR(@CurrentDate), 1, 1),
        DATEFROMPARTS(YEAR(@CurrentDate), 12, 31),
        YEAR(@CurrentDate) * 100 + MONTH(@CurrentDate),
        FORMAT(@CurrentDate, 'yyyy MMMM'),
        MONTH(@CurrentDate),
        DATEFROMPARTS(YEAR(@CurrentDate), MONTH(@CurrentDate), 1),
        EOMONTH(@CurrentDate),
        DAY(EOMONTH(@CurrentDate)),
        DATENAME(MONTH, @CurrentDate),
        LEFT(DATENAME(MONTH, @CurrentDate), 3),
        DATEADD(DAY, -((DATEPART(WEEKDAY, @CurrentDate) + 5) % 14), @CurrentDate),
        DATEADD(DAY, 13 - ((DATEPART(WEEKDAY, @CurrentDate) + 5) % 14), @CurrentDate),
        DATEPART(WEEK, @CurrentDate),
        (DATEPART(DAY, @CurrentDate) - 1) / 7 + 1,
        DATEADD(DAY, 1 - DATEPART(WEEKDAY, @CurrentDate), @CurrentDate),
        DATEADD(DAY, 7 - DATEPART(WEEKDAY, @CurrentDate), @CurrentDate),
        DAY(@CurrentDate),
        DATENAME(WEEKDAY, @CurrentDate),
        LEFT(DATENAME(WEEKDAY, @CurrentDate), 3),
        DATEPART(WEEKDAY, @CurrentDate),
        DATEPART(DAYOFYEAR, @CurrentDate),
        CASE WHEN MONTH(@CurrentDate) >= 7 THEN YEAR(@CurrentDate) ELSE YEAR(@CurrentDate) - 1 END,
        CASE 
            WHEN MONTH(@CurrentDate) BETWEEN 7 AND 9 THEN 1
            WHEN MONTH(@CurrentDate) BETWEEN 10 AND 12 THEN 2
            WHEN MONTH(@CurrentDate) BETWEEN 1 AND 3 THEN 3
            ELSE 4
        END,
        CASE WHEN MONTH(@CurrentDate) >= 7 THEN MONTH(@CurrentDate) - 6 ELSE MONTH(@CurrentDate) + 6 END,
        DATEDIFF(DAY, @StartDate, @CurrentDate),
        DATEDIFF(WEEK, @StartDate, @CurrentDate),
        DATEDIFF(WEEK, @StartDate, @CurrentDate) / 2,
        DATEDIFF(MONTH, @StartDate, @CurrentDate),
        DATEDIFF(YEAR, @StartDate, @CurrentDate),
        CASE WHEN DATEPART(WEEKDAY, @CurrentDate) IN (1, 7) THEN 1 ELSE 0 END,
        CASE WHEN EXISTS (SELECT 1 FROM @PublicHolidays WHERE HolidayDate = @CurrentDate) THEN 1 ELSE 0 END;

    SET @CurrentDate = DATEADD(DAY, 1, @CurrentDate);
END;

```

</details>

![image](https://github.com/user-attachments/assets/7c4b7dae-bd53-426c-b70d-dfa8c3718635)

An enterprise date table is typically well-structured and offers a more robust, scalable solution. If such a table already exists, it is highly recommended to incorporate it directly into any new semantic model. Recreating it using tools like Power Query should be avoided, especially when the existing table is centrally maintained and shared across multiple systems beyond Power BI. This approach promotes consistency, minimises duplication, and ensures alignment across the organisation’s reporting and analytics ecosystem.

## DAX
To build a standard date table in Power BI, we can use either CALENDAR() or CALENDARAUTO() DAX functions.

* CALENDAR() generates a continuous range of dates between a specified start and end date.
* CALENDARAUTO(), automatically determines the date range based on the data in the model.

In this example, we’ll use CALENDAR() to define a fixed date range starting from 01/01/2018 to 31/12/2028. To create the table:

* In Power BI Desktop, go to Modeling > New Table

1. 
```sql
DateTable_DAX = CALENDAR(DATE(2018, 01, 01), DATE(2028, 12, 31))
```

2. Year
```sql
Year = YEAR(DateTable_DAX[Date])
```

3. Month Number
```sql
MonthNum = MONTH(DateTable_DAX[Date])
```

4. Week Number
```sql
WeekNum = WEEKNUM(DateTable_DAX[Date])
```

5. WeekDay
```sql
WeekDay = FORMAT(DateTable_DAX[Date], "DDDD")
```

6. Month
```sql
Month = FORMAT(DateTable_DAX[Date], "MMMM")
```

Once created, this table is now part of the semantic model, but to fully integrate it, the relationship needs to be created.

## Power Query

Using Power Query (M) to create a date table is often preferred over the DAX approach when performance is a priority, especially for large datasets, or when more advanced transformations, such as custom fiscal calendars or holiday logic are required. It also offers easier integration with external data sources and a more intuitive, visual interface for users less familiar with DAX. Additionally, Power Query enables better reusability across reports and helps maintain a cleaner, more efficient semantic model by generating the table during data load rather than at runtime.

* In the Queries pane on the left, right-click in the blank area and choose New Query > Blank Query from the context menu.

![image](https://github.com/user-attachments/assets/dff71f54-4764-4197-a65a-b5cf5265276b)

![image](https://github.com/user-attachments/assets/ed9ca6bd-f9ea-4398-9058-f400d7427844)

```sql
= List.Dates(#date(2018,01,01), 365*10, #duration(1,0,0,0))
```

* Transform > To Table (converts from Source to Table)

![image](https://github.com/user-attachments/assets/e109b01b-53ac-40b9-8860-0d6e03bfb1d5)

![image](https://github.com/user-attachments/assets/d4582d62-4266-450d-8f26-60fe82681594)

* Add columns to see dates in terms of year, month, week, and day so that it is possible to build a hierarchy in the visuals.

1. Change the column type to Date type.
![image](https://github.com/user-attachments/assets/bff9535d-f320-44bd-b3e8-08500838c71f)

2. Add Column > select the drop-down menu under Date > and then select Year, Month and so on.
![image](https://github.com/user-attachments/assets/03840f52-0a41-4f44-98b9-509a4d3c5e00)

# Mark as Official Date Table
Right-click the name of the table > select _Mark as date table_. This will remove autogenerated hierarchies from the Date field in this table.

![image](https://github.com/user-attachments/assets/d7a97eb7-588b-4f34-b267-f5a5e59d7f16)


# Source & Demo File
* [Microsoft Learn - Create a date table](https://learn.microsoft.com/en-us/training/modules/design-model-power-bi/3-date-table)
* [Create date tables in DAX and Power Query.zip](https://github.com/user-attachments/files/20514995/Create.date.tables.in.DAX.and.Power.Query.zip)
