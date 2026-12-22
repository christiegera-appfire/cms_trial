# Analyze a Scatterplot report

Once you've generated a Scatterplot report, you can analyze performance trends, identify outliers, and investigate individual work items or SLA cycles. You can also customize the chart, filter the results, and export data for further analysis.

## Understand your report

Each point on the scatterplot represents a work item or completed SLA cycle. What the points measure depends on the report type.

|  | **Workflow-based report** | **SLA-based report** |
| --- | --- | --- |
| **Each point represents** | A resolved work item | A completed SLA cycle |
| **Horizontal axis** | Work item resolution date | SLA end date |
| **Vertical axis** | Cycle time | SLA cycle time (%) |

In **Workflow-based reports**, points higher on the chart represent longer cycle times. For example, if most work items take two to three days to complete but a few take more than ten days, those points may indicate delays worth investigating.

![Example of a workflow-based report. ](/cms_trial/assets/6893e023-f35b-4339-87d0-7e2c991c5030.png)

In **SLA-based reports**, cycle time is expressed as a percentage of the SLA target. The horizontal line at **100%** represents the SLA target. Values above 100% indicate a breach.

![Example of an SLA-based report.](/cms_trial/assets/8676a13b-f5b9-4e69-9662-4bf3d82996bf.png)

For example, if an SLA has a five-day target and is completed in three days, its SLA cycle time is 60%. If it takes six days, its SLA cycle time is 120%, meaning the SLA was breached.

A work item can appear more than once if it has multiple completed SLA cycles.

### Review performance metrics

The **Performance overview** at the top of the report summarizes performance using the following metrics:

![Workflow-based report, Performance overview.](/cms_trial/assets/161c084d-8208-4389-8a5a-2c38bf4977fd.png)![SLA-based report, Performance overview.](/cms_trial/assets/45fe75b9-d813-4a6a-a9a3-dbaba882e56d.png)

| **Metric** | **Description** |
| --- | --- |
| **Work items** | Number of work items included in the chart. |
| **Minimum** | Lowest cycle time or SLA cycle time percentage. |
| **Maximum** | Highest cycle time or SLA cycle time percentage. |
| **Median** | Value at or below which 50% of the results fall. |
| **85th percentile** | Value at or below which 85% of the results fall. |
| **95th percentile** | Value at or below which 95% of the results fall. |

The percentile metrics help teams establish a **Service Level Expectation (SLE)**, a data-based forecast of how long similar work items are likely to take to complete.

For example, if the 85th percentile in a Workflow-based report is five days, 85% of the work items were completed within five days. Your team can use this historical data to forecast that similar work items are likely to be completed within five days with approximately 85% probability.

In SLA-based reports, percentiles represent SLA cycle time as a percentage of the target, helping teams assess how consistently they meet their SLA commitments.

## Explore your data

The scatterplot is interactive, so you can focus on specific periods, compare different groups, and investigate unusual results.

**Navigate the chart**

Drag the chart to move across the reporting period, or use the zoom controls to examine a smaller area. You can also hold **⌘** and scroll to zoom, or use **Show whole report** to restore the full view.

When several points appear close together, they're displayed as a cluster. Hover over a point or cluster to see its details, including the relevant work items, dates, and cycle times or SLA target percentages.

Click a point or cluster to view its corresponding records in the tables below the chart. To examine individual points within a cluster, zoom in further.

**Customize the display**

Click **Display** to adjust how the chart presents your data.

![Display options for Scatterplot reports.](/cms_trial/assets/fe2a9135-7e93-4a0b-b89b-b9702f4e07c5.png)

You can:

- **Show or hide the trend line** to see how performance changes over time. The trend uses a 7-day rolling median, with a shaded band representing the middle 50% of values. Under **Calculated from**, choose whether it uses all report data or only the visible area.
- **Customize percentile lines** to compare results against different thresholds. The 50th (median), 85th, and 95th percentiles are displayed by default. You can add or remove lines and specify custom percentiles between 1 and 99.
- **Change point colors** using **Color by** to distinguish work items by fields such as Priority, Assignee, or Work type.

For example, you can color points by Priority and display the 85th percentile line to compare high-priority work items against the overall performance threshold.

Changing the chart display doesn't alter the underlying report data.

**Filter the results**

Use **Filter** above the chart to focus on specific work items or SLA cycles.

![Filter options in Scatterplot reports.](/cms_trial/assets/72089b92-30bc-4311-899a-bffec78cd290.png)

1. Click **Filter**.
2. Select a category, such as **Spaces**, **Work item fields**, or **SLAs**.
3. Choose the values you want to display.

The available options depend on the report configuration. You can combine filters to narrow the results further and use **Reset filters** to clear your selections.

Filters change which data points are displayed without altering the underlying report metrics.

### Investigate results in the tables

Below the chart, you can examine the data in two ways:

#### Breakdown

Compare performance across different groups of work items. You can group results by up to three fields. For example, grouping by **Space**, **Priority**, and **Assignee** lets you compare performance across different teams and work item categories.

![Workflow-based report, Breakdown section.](/cms_trial/assets/38138e30-86aa-40c5-a7ed-a756bd5c5827.png)![SLA-based report, Breakdown section.](/cms_trial/assets/c88f0033-3300-48f7-be3b-8cf029973061.png)

The table displays metrics such as minimum, median, percentile values, and maximum. SLA-based reports also include **Compliance (%)**, which shows the percentage of SLA cycles that met their targets.

Expand or collapse groups to explore the results in more detail.

#### Work items

The **Work items** table provides a closer look at individual records, including their cycle times or SLA target values. You can use it to identify work items that took unusually long or SLA cycles that exceeded their targets.

![Workflow-based report, Work items section.](/cms_trial/assets/0b34587b-6eae-4233-bcdd-553a05014202.png)![SLA-based report, Work items section.](/cms_trial/assets/f6176cde-2d9e-443a-b6c7-aa47ee196a3e.png)

When you select a point or cluster on the chart, the tables show the corresponding data. Clear the selection to return to the full results.

## Export and share reports

You can export report data as CSV files for further analysis or sharing outside Time to SLA.

- To export grouped results, open **Breakdown**, configure the grouping fields, and click **Export breakdown**.

  ![Export button in Breakdown section.](/cms_trial/assets/991ddbe2-2066-40ea-9878-b6641d4e0fc8.png)
- To export individual records, open **Work items** and click **Export work items**.

To share a report, click **Share** and grant access to users, groups, or spaces. You can assign **Viewer** access to people who only need to review the results or **Editor** access to those who need to modify the report.

![Share button.](/cms_trial/assets/90412542-4e59-49b7-9864-db4861c46f59.png)

Report permissions override Jira permissions. Users with access to a report can see all work items included in it, even if they don't have permission to view those work items individually in Jira. Make sure you share reports only with the appropriate users.