Power BI calculation groups are useful when the same calculation needs to be applied to several measures. They reduce duplicated DAX and keep the semantic model easier to understand and maintain. A common example is applying Current Month and Previous Month logic to several retail measures.

## Base measures

Start by creating measures that do not contain any period filters.

```DAX
Total Revenue =
SUM ( 'Sales'[Revenue Amount] )
```

```DAX
Total Orders =
DISTINCTCOUNT ( 'Sales'[Order ID] )
```

```DAX
Average Order Value =
DIVIDE (
    [Total Revenue],
    [Total Orders]
)
```

These measures calculate the result using the existing filter context. The calculation group will apply the required reporting period.

## Report Period calculation group

Create a Power BI calculation group called `Report Period` with a column called `Period`.

Add the following calculation items.

### Current Month

This calculation returns results from the first day of the current month through today.

```DAX
CALCULATE (
    SELECTEDMEASURE(),
    REMOVEFILTERS ( 'Date' ),
    DATESBETWEEN (
        'Date'[Date],
        DATE ( YEAR ( TODAY() ), MONTH ( TODAY() ), 1 ),
        TODAY()
    )
)
```

### Previous Month

This calculation returns results for the full previous calendar month.

```DAX
CALCULATE (
    SELECTEDMEASURE(),
    REMOVEFILTERS ( 'Date' ),
    DATESBETWEEN (
        'Date'[Date],
        EOMONTH ( TODAY(), -2 ) + 1,
        EOMONTH ( TODAY(), -1 )
    )
)
```

`SELECTEDMEASURE()` represents whichever base measure is being evaluated. The same calculation items can therefore be applied to Total Revenue, Total Orders and Average Order Value.

## Using the calculation group in a visual

Add a base measure to the visual:

```text
Total Revenue
```

Add the calculation group column to a slicer, legend or matrix column:

```text
'Report Period'[Period]
```

Power BI will apply either Current Month or Previous Month to Total Revenue based on the selected calculation item.

The same calculation group can be used with the other base measures without creating additional period logic.

## Creating measures that invoke the calculation group

Some visuals need to show Current Month and Previous Month at the same time. In this case, create small presentation measures that invoke the relevant calculation items.

```DAX
Revenue Current Month =
CALCULATE (
    [Total Revenue],
    REMOVEFILTERS ( 'Report Period' ),
    'Report Period'[Period] = "Current Month"
)
```

```DAX
Revenue Previous Month =
CALCULATE (
    [Total Revenue],
    REMOVEFILTERS ( 'Report Period' ),
    'Report Period'[Period] = "Previous Month"
)
```

The same pattern can be used for Total Orders.

```DAX
Orders Current Month =
CALCULATE (
    [Total Orders],
    REMOVEFILTERS ( 'Report Period' ),
    'Report Period'[Period] = "Current Month"
)
```

```DAX
Orders Previous Month =
CALCULATE (
    [Total Orders],
    REMOVEFILTERS ( 'Report Period' ),
    'Report Period'[Period] = "Previous Month"
)
```

These presentation measures do not duplicate the date logic. The period definitions remain centrally managed in the calculation group.

## When to use calculation groups

Use Power BI calculation groups when the evaluation of a measure changes but the underlying measure remains the same.

Good use cases include:

1. Current Month and Previous Month

2. Month to Date, Quarter to Date and Year to Date

3. Actual, budget and variance

4. Currency conversion

5. Percentage and absolute values

* Calculation groups should not replace normal dimensions. Fields such as Product, Store, Customer and Region should remain dimensions that filter measures through model relationships.
* Calculation groups reduce redundant measures by applying reusable calculation items to existing explicit measures. They are primarily a maintainability feature, not an automatic performance optimisation.
* Use calculation groups when 3 or more measures require the same calculation pattern. Typical uses include time intelligence calculations such as YTD and MTD, currency conversions, and comparisons between actual and target values.

## Source:
* https://learn.microsoft.com/en-gb/training/modules/design-semantic-models-scale/4-calculation-patterns?source=learn