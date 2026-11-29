# Budget vs Actual Financial Performance Dashboard | Power BI

## Project Overview

An interactive Power BI dashboard designed to analyze budgeted expenditure, actual spending and financial variances across departments, regions and reporting years.

This project demonstrates Financial Planning and Analysis (FP&A), variance analysis, financial reporting and business intelligence to support informed financial decisions.

## Project Objectives

* Monitor actual expenditure against allocated budgets.
* Identify favorable and unfavorable financial variances.
* Evaluate departmental financial performance.
* Identify spending patterns and cost optimization opportunities.
* Support financial planning and executive decision making.

## Tools and Technologies

* Microsoft Power BI
* Power Query
* DAX
* Conditional Formatting
* Financial Analysis
* Data Visualization

## Dashboard Preview

![Dashboard Preview](Dashboard-View.png)

## Key Performance Indicators

| Financial KPI | Value |
|---|---:|
| Total Actual | $889.47M |
| Total Budget | $794.98M |
| Total Variance | $94.49M |
| Variance Percentage | 11.89% |

## Dashboard Features

* Interactive Department, Region and Year slicers.
* Financial KPI cards for budget and actual expenditure.
* Departmental performance matrix with conditional formatting.
* Expense category comparison using a combination chart.
* Financial performance summary and business recommendations.

## DAX Measures

### Total Actual

```dax
Total Actual = SUM('Financial Data'[Actual])
```

### Total Budget

```dax
Total Budget = SUM('Financial Data'[Budget])
```

### Total Variance

```dax
Total Variance = [Total Actual] - [Total Budget]
```

### Variance Percentage

```dax
Variance % = DIVIDE([Total Variance], [Total Budget], 0)
```

## Conditional Formatting

| Condition | Financial Status | Color |
|---|---|---|
| Actual < Budget | Favorable | Green |
| Actual = Budget | On Budget | Gray |
| Actual > Budget | Unfavorable | Red |

## Key Financial Insights

* Actual expenditure exceeded the allocated budget by $94.49 million.
* Overall expenditure was 11.89% above budget.
* Marketing recorded the highest departmental budget overrun, followed by HR and Sales.
* All six departments exceeded their allocated budgets.
* Finance recorded the lowest departmental budget variance.

## Business Recommendations

* Strengthen departmental expenditure controls.
* Investigate major budget variance drivers.
* Improve budgeting and forecasting accuracy.
* Conduct regular financial performance reviews.
* Identify potential cost optimization opportunities.

## Skills Demonstrated

* Financial Planning and Analysis (FP&A)
* Budgeting and Variance Analysis
* Financial Reporting
* Power BI and DAX
* KPI Development
* Business Intelligence
* Financial Storytelling

## Final Conclusion

The dashboard transforms financial data into actionable business insights through interactive reporting and variance analysis. The identified budget overrun of 11.89% highlights the need for stronger cost controls, improved financial planning and continuous expenditure monitoring.

This project demonstrates the practical application of financial analytics and business intelligence to support strategic financial decision making.

## Author

### Harsh Patel

Financial Analyst | FP&A | Financial Modeling | Power BI | SQL | Python
