# Healthcare Analytics Dashboard

An interactive Power BI report for exploring healthcare records, hospital stays, billing amounts, insurance distribution and admission trends.

[Open Power BI report file](DashBoard.pbix) · [View dashboard screenshot](Screenshot%202026-04-26%20213919.png)

## Dashboard preview

![Healthcare analytics dashboard showing patient-count, stay and billing KPIs, demographic breakdowns, medical conditions, insurance and admissions over time](Screenshot%202026-04-26%20213919.png)

## Business questions

- Which age groups account for the largest share of patient records?
- How are admission records distributed across medical conditions and test-result categories?
- How evenly are records distributed across insurance providers?
- How do admission counts vary by year and age group?

## Dashboard overview

| Visual | Purpose |
| --- | --- |
| KPI cards | Summarize patient count, average stay and total billing |
| Age-group bar chart | Compare record counts by age group |
| Stacked medical-condition chart | Compare admission counts and test-result categories |
| Insurance-provider donut chart | Compare the distribution of patient-name counts |
| Annual admission area chart | Analyze admission counts by year and age group |
| Gender and blood-group slicers | Filter the report interactively |

## Snapshot insights

The included report screenshot displays the following rounded values. These describe the report's displayed metrics, not verified counts of unique individuals.

| Metric | Displayed value |
| --- | ---: |
| Patients | 55.50K |
| Average stay | 15.51 days |
| Billing amount | 1.42 billion (currency not specified in screenshot) |

- The **66+** age group has the largest displayed count (approximately 16.3K).
- Records are distributed relatively evenly across the five displayed insurance providers.
- The admission chart covers 2019–2024. The lower counts in 2024 should not be interpreted as declining admissions until the date coverage is verified.

## Technology

- Microsoft Power BI Desktop
- Interactive KPI cards, charts and slicers
- Data modeling and business intelligence reporting

## Explore the report

1. Download or clone this repository.
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) on Windows.
3. Open `DashBoard.pbix`.
4. Explore the gender and blood-group slicers and cross-filter the visualizations.

The original source dataset is not included as a separate file. The screenshot is available for readers without Power BI. A data-source refresh may require the original accessible dataset and configuration.

## Repository contents

| File | Description |
| --- | --- |
| `DashBoard.pbix` | Power BI report |
| `Screenshot 2026-04-26 213919.png` | Dashboard preview |
| `README.md` | Documentation |

## Limitations and next steps

- Document the source dataset, license, field definitions and measure formulas.
- Confirm whether the patient KPI counts records or distinct patients.
- Specify billing currency and date completeness.
- Check that data is anonymized or synthetic before distributing or publishing an interactive report containing row-level information.

This project demonstrates business intelligence and reporting skills. It is an educational analysis, not clinical guidance or a validated healthcare decision system.
