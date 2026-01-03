# HR Analytics Employee Attrition Dashboard
This Power BI dashboard identifies key drivers of employee attrition, quantifies financial impact, and prioritizes retention efforts using [IBM's HR Analytics dataset.](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset?spm=a2ty_o01.29997173.0.0.665d5171KEH8Jg)

## Business Problem
The company is experiencing high employee turnover, which is costly in terms of recruitment, onboarding, and lost productivity. Leadership needed to:
 – Identify which employees were most likely to leave
 – Understand the key drivers of turnover
 – Prioritize retention efforts to maximize ROI
 
## Key Insights
1. 36% of new hires leave within their first year; this is the highest attrition risk group.
2. 106 high-performing employees are at risk of attrition.
3. 25-34 age group accounts for 47% of departures.
4. Sales department has the highest attrition of 21% vs 16% company average.
5. Total Annual attrition cost: $20.4M; a 20% reduction would save $4.1M.
6. Top drivers: Overtime, low job satisfaction, and poor work-life balance.

## Dashboard Pages
1. Attrition Risk Overview: KPIs, cost impact, tenure group risk, and department trends.
2. Workforce Snapshot: Demographics.
3. Retention Priority List: Actionable list of high performers at high risk.

## Key Metrics & DAX Measures

| Measure                     | DAX Formula                                                                                                                                     |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Attrition Rate         | `DIVIDE(CALCULATE(COUNTROWS('IBM HR data'), 'IBM HR data'[Attrition] = "Yes"), COUNTROWS('IBM HR data'))`                                       |
| Total Attrition Cost   | `CALCULATE(SUMX('IBM HR data', 'IBM HR data'[MonthlyIncome] * 12 * 1.5), 'IBM HR data'[Attrition] = "Yes")`                                     |
| Avg Attrition Cost    | `DIVIDE([Total Attrition Cost], CALCULATE(COUNTROWS('IBM HR data'), 'IBM HR data'[Attrition] = "Yes"))`                                         |
| High Performers at Risk| `CALCULATE(COUNTROWS('IBM HR data'), 'IBM HR data'[HighPerformerAtRisk] = "Yes")`                                                              |
| Attrition % by Tenure | `DIVIDE(CALCULATE(COUNTROWS('IBM HR data'), 'IBM HR data'[Attrition] = "Yes"), COUNTROWS('IBM HR data'))`                                       |
| Potential Savings (20%) | `[Total Attrition Cost] * 0.20`     |

• **HighPerformerAtRisk** is a custom column calculated using Power Query based on:
PerformanceRating = 4 AND JobInvolvement >= 3 AND (OverTime = "Yes OR JobSatisfaction <= 2 OR WorkLifeBalance <= 2)
• Replacement cost assumes 1.5x annual salary.

## Business Impact
This dashboard can be used by HR to:
1. Target retention efforts where they matter most.
2. Justify investment in onboarding and manager training.
3. Reduce turnover costs by focusing on root causes.

## Tools
Power BI, DAX, and Power Query.
