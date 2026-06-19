# DAX Measures Documentation

## Project

**Ireland Workforce, Earnings and Labour Cost Analytics Dashboard**

This document contains the DAX measures and calculated columns used in the Power BI dashboard developed using the EHQ53 dataset from Ireland's Central Statistics Office (CSO).

---

# 1. Total Employment

### Purpose

Calculates the total employment value from the dataset.

### DAX Measure

```DAX
Total Employment =
CALCULATE(
    SUM('EHQ53'[VALUE]),
    'EHQ53'[Statistic Label] = "Employment"
)
```

### Usage

* KPI Card
* Employment Trend Analysis
* Sector Employment Comparison
* Decomposition Tree

---

# 2. Average Weekly Earnings

### Purpose

Calculates the average weekly earnings across all selected records.

### DAX Measure

```DAX
Avg Weekly Earnings =
CALCULATE(
    AVERAGE('EHQ53'[VALUE]),
    'EHQ53'[Statistic Label] = "Average Weekly Earnings"
)
```

### Usage

* KPI Card
* Earnings Trend Analysis
* Sector Earnings Comparison
* Heatmap Visualization

---

# 3. Average Hourly Earnings

### Purpose

Calculates the average hourly earnings across all selected records.

### DAX Measure

```DAX
Avg Hourly Earnings =
CALCULATE(
    AVERAGE('EHQ53'[VALUE]),
    'EHQ53'[Statistic Label] = "Average Hourly Earnings"
)
```

### Usage

* KPI Card
* Earnings Dashboard
* Scatter Plot Analysis
* Workforce Compensation Analysis

---

# 4. Average Labour Cost

### Purpose

Calculates the average hourly total labour cost.

### DAX Measure

```DAX
Avg Labour Cost =
CALCULATE(
    AVERAGE('EHQ53'[VALUE]),
    'EHQ53'[Statistic Label] = "Average Hourly Total Labour Costs"
)
```

### Usage

* KPI Card
* Labour Cost Trend Analysis
* Waterfall Chart
* Scatter Plot Analysis

---

# 5. Employment Growth Percentage

### Purpose

Calculates quarter-over-quarter employment growth.

### DAX Measure

```DAX
Employment Growth % =
VAR CurrentEmployment =
    [Total Employment]

VAR PreviousEmployment =
    CALCULATE(
        [Total Employment],
        DATEADD(
            'EHQ53'[Quarter Start Date],
            -1,
            QUARTER
        )
    )

RETURN
DIVIDE(
    CurrentEmployment - PreviousEmployment,
    PreviousEmployment
)
```

### Usage

* KPI Card
* Growth Monitoring
* Employment Performance Tracking

### Formula

Employment Growth (%) =

(Current Employment − Previous Quarter Employment)

÷ Previous Quarter Employment

× 100

---

# 6. Quarter Start Date

### Purpose

Creates a valid date field from the quarter text value (e.g., 2018Q1, 2024Q3). This enables quarter-based calculations and time intelligence functions.

### DAX Calculated Column

```DAX
Quarter Start Date =
DATE(
    VALUE(LEFT('EHQ53'[Quarter],4)),
    SWITCH(
        RIGHT('EHQ53'[Quarter],2),
        "Q1",1,
        "Q2",4,
        "Q3",7,
        "Q4",10
    ),
    1
)
```

### Example Output

| Quarter | Quarter Start Date |
| ------- | ------------------ |
| 2018Q1  | 01-Jan-2018        |
| 2018Q2  | 01-Apr-2018        |
| 2018Q3  | 01-Jul-2018        |
| 2018Q4  | 01-Oct-2018        |

### Usage

* Time Intelligence Functions
* Quarter-over-Quarter Growth
* Trend Analysis
* Forecasting

---

# Dashboard Applications

The above DAX measures were used throughout the Power BI dashboard for:

* Executive KPI Monitoring
* Employment Trend Analysis
* Earnings Analytics
* Labour Cost Analysis
* Workforce Composition Analysis
* Sector Comparison
* Decomposition Tree Analysis
* Scatter Plot Relationship Analysis
* Interactive Dashboard Filtering

---

# Skills Demonstrated

* DAX Calculations
* Time Intelligence
* KPI Development
* Business Intelligence Reporting
* Data Modeling
* Workforce Analytics
* Interactive Dashboard Design
* Power BI Data Visualization

```
```
