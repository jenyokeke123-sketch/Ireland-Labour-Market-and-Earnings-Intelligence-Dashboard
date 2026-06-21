# Ireland Labour Market & Earnings Intelligence Dashboard

<p align="center">
  <img src="Images/Banner.png" alt="Project Banner">
</p>

## Overview

This project presents an interactive Power BI dashboard developed using Ireland's labour market dataset (EHQ53) published by the Central Statistics Office (CSO) through Data.gov.ie. The dashboard provides insights into employment, earnings, working hours, and labour costs across different economic sectors and employee groups between 2018 and 2026.

The project demonstrates the use of Power BI, Power Query, DAX, and business intelligence techniques to transform raw labour market data into actionable insights through interactive visualizations and KPI monitoring.

---

## Research Question

**How have employment, wages, working hours, and labour costs evolved across industries and employee groups in Ireland from 2018 to 2026?**

---

## Dataset Information

**Dataset:** EHQ53 - Average Earnings, Hours Worked, Employment and Labour Costs

**Source:** https://ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/EHQ53/CSV/1.0/en

            Data.gov.ie / Central Statistics Office (CSO) Ireland

**Time Period:** 2018 Q1 – 2026 Q1

**Format:** CSV

### Key Attributes

| Attribute                    | Description                               |
| ---------------------------- | ----------------------------------------- |
| Quarter                      | Reporting period                          |
| Statistic Label              | Employment, Earnings, Labour Cost metrics |
| Type of Employee             | Employee classification                   |
| NACE Rev 2.1 Economic Sector | Industry classification                   |
| Value                        | Numerical measurement                     |

---

## Project Architecture

The project follows a Business Intelligence workflow consisting of data acquisition, preprocessing, data modelling, DAX calculations, dashboard development, and insight generation.

<p align="center">
  <img src="Architecture/Architecture diagram.png" alt="Architecture Diagram" width="900">
</p>

---

## Dashboard Pages

### Page 1 – Executive Overview

Provides a high-level summary of labour market performance using KPI cards and sector-level visualizations.

#### Features

* Total Employment KPI
* Employment Growth KPI
* Average Hourly Earnings KPI
* Average Weekly Earnings KPI
* Average Labour Cost KPI
* Employment Trend Analysis
* Sector Contribution Treemap

---

### Page 2 – Earnings Analytics

Analyzes wage and labour cost trends over time and across industries.

#### Features

* Labour Cost Trend
* Weekly Earnings Trend
* Hourly Earnings Trend
* Sector Earnings Heatmap

---

### Page 3 – Employment Analytics

Examines workforce distribution across sectors and employee categories.

#### Features

* Employment by Sector
* Employee Type Distribution
* Sector-wise Employment Trends

---

### Page 4 – Advanced Analytics

Provides deeper analytical insights through advanced Power BI visualizations.

#### Features

* Decomposition Tree Analysis
* Earnings vs Labour Cost Scatter Plot
* Labour Cost Waterfall Analysis

---

## Dashboard Screenshots

### Executive Overview

![Dashboard Page 1](Screenshots/Dashboard-page1.png)

---

### Earnings Analytics

![Dashboard Page 2](Screenshots/Dashboard-page2.png)

---

### Employment Analytics

![Dashboard Page 3](Screenshots/Dashboard-page3.png)

---

### Advanced Analytics

![Dashboard Page 4](Screenshots/Dashboard-page4.png)

---

## DAX Measures Implemented

The dashboard uses custom DAX measures for KPI calculations and trend analysis.

### Implemented Measures

* Total Employment
* Average Weekly Earnings
* Average Hourly Earnings
* Average Labour Cost
* Employment Growth Percentage
* Quarter Start Date

Detailed measure definitions are available in:

```text
DAX-Measures/dax-measures.md
```

---

## Key Insights

### Employment Trends

* Employment levels generally increased across the observed period.
* Wholesale and Retail Trade remained one of the largest employment sectors.

### Earnings Analysis

* Information and Communication consistently recorded the highest earnings.
* Average weekly earnings demonstrated steady long-term growth.

### Labour Cost Analysis

* Labour costs increased alongside earnings across most sectors.
* Higher labour costs were generally associated with higher hourly earnings.

### Sector Comparison

* Significant differences exist between industries in both employment levels and compensation patterns.
* Service-oriented and technology-driven sectors tend to report higher earnings than hospitality-related sectors.

---

## Technologies Used

* Power BI Desktop
* Power Query
* DAX (Data Analysis Expressions)
* Microsoft Excel / CSV Data Sources

---

## Skills Demonstrated

* Business Intelligence
* Data Visualization
* Dashboard Development
* KPI Reporting
* Workforce Analytics
* Trend Analysis
* DAX Calculations
* Power BI Data Modelling
* Interactive Reporting
* Sector Performance Analysis

---

## Repository Structure

```text
Ireland Labour Market & Earnings Intelligence Dashboard
│
├── Dashboard
│   └── Ireland_Workforce_Analytics.pbix
│
├── Dataset
│   └── EHQ53.csv
│
├── Architecture
│   └── architecture-diagram.png
│
├── Screenshots
│   ├── Dashboard-page1.png
│   ├── Dashboard-page2.png
│   ├── Dashboard-page3.png
│   └── Dashboard-page4.png
│
├── DAX-Measures
│   └── dax-measures.md
│
├── Images
│   └── Banner.png
│
└── README.md
```

---

## Future Enhancements

* Forecasting of employment and earnings trends
* Additional labour market indicators
* Regional workforce analysis
* Automated data refresh using Power BI Service
* Advanced predictive analytics

---

## Author

**Michelle Obi**

Research Project

Power BI | Data Analytics | Business Intelligence | Data Visualization
