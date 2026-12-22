# Work Items Entering Status by Date

## Overview

Track the number of issues entering specific statuses or group statuses over selected dates. Identify trends, bottlenecks, or workflow shifts.

- **Workflow Insights:** See when issues enter key statuses or group statuses to track trends over time.
- **Bottleneck Detection:** Identify slowdowns or drop-offs in issue flow.
- **Flexible Visualization:** Choose different type of charts like multi line charts, stacked/grouped bar chars or stacked area charts.

Image — asset pipeline pending  
Examples of different chart configurations

---

## Configure your transitions

Configure status groups to track when issues **first or last enter selected statuses**. The report counts issues by date based on their first transition or last transition into each group, this option can be configured by status or status group. You can add multiple transition statuses per **Status group**.

Image — asset pipeline pending  
Dashboard Hub transition fields for work items entering status by date

Jira statuses can be entered multiple times during an issue's lifecycle. Use the first-last toggle to calculate time based on either the first or last transition into a status.

Image — asset pipeline pending  
Dashboard Hub Work Items Entering Status by Date status selector

## Report type

### Report by date

Track the number of issues entering specific statuses over selected dates (day, week, month, quarter, year). This allows teams to track and analyze status durations across the whole portfolio, seeing its evolution over time, plotted against a timeline.

Select any of the four **view types**: Multi-Line chart, Stacked Area chart, Stacked Bar chart, or Grouped. Each segment (for example, each line in the multi-line) represents one status transition.

Image — asset pipeline pending  
Dashboard Hub Work Items Entering Status by Date issue report

### Switch Between Chart and Table View

A switch in the gadget header lets users choose to display the chart or a table with the underlying data. [table data icon] to switch to the chart view and [chart table icon] to switch to the table view.

This option is available in the gadget’s main view when the dashboard is in **view mode**.

Image — asset pipeline pending  
Dashboard Hub Work Items Entering Status by Date date report

---

## Configuration

### History to retrieve

To improve the precision of your report, you can trim the issue history. Thus, you can filter out historical data within a specified timeframe. This involves choosing both a "before" and "after" date to exclude data, ensuring that the time in status of relevant issues during that period is excluded from calculations.

Image — asset pipeline pending  
Dashboard Hub trim dates setting

### Format

You can display the time in five different formats: days, weeks, months, quarters, and years.

### Show statistics

You can select which statistics to display in the report. All available statistics are shown by default.

Image — asset pipeline pending  
Dashboard Hub work items entering status statistics table

## Customizations

### Custom colors

The color picker lets you to select the color for each segment or value using hexadecimal code, RGB, or our predefined 24-color palette (selected for optimal contrast and tone).

Image — asset pipeline pending  
Charts extra settings color configuration panel

### Hide segments

When you click the **Eye** icon, the corresponding segment is hidden (or shown) in the chart.

### Reorder segments

Just drag and drop any segment or value from the six dots on the left side of the segments and move it upwards or downwards to the correct place, and the chart will be updated accordingly.

---

## Dashboards

This gadget is not included in any pre-defined dashboard.