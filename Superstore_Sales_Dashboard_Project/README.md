# Superstore Sales Dashboard Project

**Excel analytics · Jira Scrum planning · Team leadership**

## Project overview

A collaborative Superstore sales analysis and dashboard project, combining sales, profit, category, product, returns and shipping analysis with Jira-based task planning and tracking. The project was undertaken by a **10-person team**. I served as **team leader and Jira project administrator**.

> **Portfolio note:** The Jira import file documents planned assignments and acceptance criteria. Screenshots document selected states of the Jira project. They should not be treated as a complete audit trail of every completed task. The dashboard screenshot below was supplied by the project lead; the downloadable Excel workbook contains a reconstructed dashboard based on retained PivotTables because the original dashboard worksheet was unavailable.

## Dashboard preview

![Superstore Sales Performance Dashboard](Dashboard/Superstore_Dashboard_Final.png)

[Open the Excel dashboard and underlying PivotTables](Dashboard/Superstore_Sales_Dashboard_Rebuilt.xlsx)

### Headline results

| Metric | Value |
|---|---:|
| Total sales | $1,565,804.32 |
| Total profit | $175,262.11 |
| Profit margin | 11.2% |
| Returned lines (as counted in the PivotTable) | 287 |

*These figures come from the supplied Excel PivotTable summaries. The return metric counts records in the source's returned category breakdown, not necessarily distinct returned orders.*

## Business questions

- Which regions contribute most to sales and profit?
- How do sales and profit vary by month?
- Which product categories and individual products perform best or worst?
- What do the available returns and shipping measures reveal?

## Dataset and analytical process

### 1. Data understanding and assessment

The Excel workbook contains transaction-level Superstore records, including order and shipping dates, geographic dimensions, product categories, sales, quantity and profit. The Jira plan allocated dataset inspection, data-type checks, missing-value and duplicate checks, and preparation of a data dictionary. **These are planned work items; the import alone does not prove how each check was executed.**

### 2. Data preparation and quality review

The Jira plan specified checks for duplicates, missing values, date formats, inconsistent category labels, returns-related fields, and negative or zero profits. For reproducibility, any data cleaning should be documented with a before/after record count and a transformation log. The retained workbook includes raw and analysis sheets; it does not provide a complete independently verified cleaning log.

### 3. Exploratory analysis with Excel PivotTables

The workbook contains PivotTable-based summaries for:

- Sales and profit by region
- Monthly sales and monthly profit trends
- Sales and profit by product category
- Top 10 products by sales and bottom 10 products by profit
- Returns by category
- Average shipping days by shipping mode

The central aggregation is **sum of Sales** or **sum of Profit**, with a count for returned records and an average for shipping days. Product rankings should be read with the metric stated in each chart title.

### 4. Dashboard development

A dashboard worksheet was reconstructed from the existing analysis, retaining the PivotTables and charts. It features headline KPIs and visual comparisons of regional, monthly and category performance. The accompanying PNG is the supplied dashboard screenshot for GitHub; the Excel file contains the reconstructed dashboard and underlying sheets.

### 5. Review and interpretation

The retained PivotTables show the West region with the highest sales and profit totals. Office Supplies has the highest sales by category, while Technology contributes the highest category profit. These are descriptive findings for this dataset, not causal explanations.

## Jira project management

The Jira import contains a **two-week sprint plan** with tasks, assigned owners, priorities, planned start and due dates, and acceptance criteria. Workstreams include initiation, data assessment, cleaning, EDA, insights, dashboard development, testing and documentation.

### My leadership and administration role

As team leader and Jira administrator, my role involved coordinating the team's work and administering the Jira project. The task allocation plan associates the project lead with the kick-off, Jira setup, role allocation, timeline planning, team approval and retrospective. The screenshots offer supporting examples of task visibility and progress monitoring. Specific completed activities should be cross-checked against the Jira history before claiming individual delivery.

### Jira evidence

| Evidence | What it illustrates |
|---|---|
| ![Task allocation list](Jira_Screenshots/Jira_Project_Task_Allocation_Anonymous.png) | Jira list view and task ownership (anonymised) |
| ![Sprint backlog](Jira_Screenshots/Jira_Sprint_Backlog.png) | Selected sprint work items and their status |
| ![Workflow board](Jira_Screenshots/Jira_Project_Workflow_Board.png) | To Do, In Progress and Done workflow stages |
| ![Calendar](Jira_Screenshots/Jira_Project_Calendar_Timeline.png) | Calendar view of scheduled work |
| ![Project completion summary](Jira_Screenshots/Jira_Project_Completion_Summary.png) | Jira status summary showing 22 Done items in the captured view |

**Schedule note:** The planning CSV specifies dates in November 2026, while a supplied calendar screenshot displays December 2026. This may reflect later scheduling changes, but the reason is not established by the supplied evidence.

## Insights and recommendations

1. **Regional planning:** investigate the West's strong sales and profit results and compare profit margins across regions.
2. **Category profitability:** examine why category sales and profit rankings differ; focus on margin rather than revenue alone.
3. **Loss-making products:** review the bottom-profit product list for pricing, discounts and cost drivers before making changes.
4. **Operational follow-up:** compare shipping times by mode and examine return patterns using distinct order identifiers where appropriate.

## Limitations

- The supplied Jira CSV is a planning/import artefact, not a complete Jira export of actual task histories.
- Jira screenshots capture specific views and dates, not the entire lifecycle.
- The original dashboard page was missing; the downloadable Excel dashboard was reconstructed from retained summaries, while the displayed screenshot was supplied by the project lead.
- Results reflect the supplied Superstore dataset and do not establish causation.
- Any publicly shared group work should be approved by contributors; names, emails and other identifying details should be removed where appropriate.

## Repository structure

```text
Superstore_Sales_Dashboard_Project/
├── README.md
├── Dashboard/
│   ├── SuperStore_Sales_Dataset new.xlsx
│   └── Superstore_Dashboard_Final.png
├── Jira_Screenshots/
│   ├── Jira_Project_Task_Allocation_Anonymous.png
│   ├── Jira_Sprint_Backlog.png
│   ├── Jira_Project_Calendar_Timeline.png
│   ├── Jira_Project_Completion_Summary.png
│   └── Jira_Project_Workflow_Board.png
└── Project_Documentation/
    └── Superstore_Sales_Analysis_Jira_Import.csv
```

## Reproducing the analysis

1. Open the Excel workbook and inspect the source data worksheets.
2. Review each named PivotTable sheet and its aggregation type.
3. Reconcile regional and category grand totals to the headline sales and profit figures.
4. Open the `Dashboard` worksheet for the reconstructed dashboard.
5. Compare Jira planning assignments with the captured Jira board and summary screenshots, distinguishing plans from observed completion.

## Credits

This was a team project. Individual task ownership is represented in the planning documentation; credit for the collective analytical deliverables belongs to the team. README narrative and dashboard preview were prepared from the supplied artefacts for portfolio presentation.
