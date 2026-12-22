# Time in Status

## Overview

Use the Time in Status gadget to identify bottlenecks and gain insights into the time issues spend in different statuses. Analyze status time per issue, per status, per assignee, or over a specific date range.

- **Bottleneck Identification**: Easily spot bottlenecks in your projects by analyzing how long statuses remain active in your Jira issues.
- **Performance Evaluation**: Evaluate team performance by seeing who's effectively moving issues through various statuses.
- **Issue Analysis**: Dive deep into individual issues to understand how much time each issue has spent in different statuses.
- **Cross-Project Reports**: Generate comprehensive reports across multiple projects to track time spent on each status, assignee, etc.

Image — asset pipeline pending  
Dashboard Hub preview time in status by date

Image — asset pipeline pending  
Dashboard Hub preview time in status per status

---

## Select statuses

You can select which statuses to include in the report. You can view individual statuses or all statuses in a specific category by selecting TO DO, IN PROGRESS, or DONE sections. Follow the following interactive demo to learn how.

<https://demo.arcade.software/JpOWTaoWEX495XpDUGQy?embed&show_copy_link=true>

### Status groups

You can create your own status groups and merge multiple statuses into a single category, simplifying and enhancing your reporting capabilities.

Some aggregations might not make sense if you combine individual statuses with groups that include some of those included statuses, for example, a group called Already done containing Failed and Completed used together with the status Failed.

Image — asset pipeline pending  
Dashboard Hub create status groups time in status

Image — asset pipeline pending  
Dashboard Hub status groups time in status

Image — asset pipeline pending  
Dashboard Hub status groups time in status chart

## Report type

### Report by status

Analyze time distribution across statuses to identify workflow bottlenecks and optimize efficiency.

Select either of the two view types: Pie chart or 1D Pivot Table

Image — asset pipeline pending  
Dashboard Hub time in status report by status pie

Image — asset pipeline pending  
Dashboard Hub time in status report by status

### Report by assignee

Evaluate how different team members are progressing through tasks and how much time they spend in each status.

Select any of the three view types: 2D Pivot Table, Stacked Bar Chart, Grouped Bar Chart

Image — asset pipeline pending  
Dashboard Hub Time in Status report preview

Image — asset pipeline pending  
Dashboard Hub Time in Status report preview

Image — asset pipeline pending  
Dashboard Hub Time in Status report preview

### Report by issue

Dive deep into individual issues to understand their status progression through their lifecycle and identify areas for improvement.

### Report by date

Track how long issues have stayed in each status for a specific period of time (day, week, month, quarter, year). This allows teams to track and analyze status durations across the whole portfolio, seeing its evolution over time, plotted against a timeline.

For example, last week:

- An issue TIS-1 was 2 hours in the **To Do** status, 3 hours in the **In Progress** status,
- and TIS-2 was 5 hours in the **To Do** status and 8 hours in the **In Progress** status.

Then, the 'Report by date' report shows for **Last Week** 7 hours in the **To Do** status and 11 hours in the **In Progress** status.

Select any of the four **view types**: Multi Line chart, Stacked Area chart, Grouped Bar chart, Stacked Bar chart. Each segment (e.g., each line in the multi-line) represents one status.

Image — asset pipeline pending  
Dashboard Hub Time in Status gadget example

### Switch between Chart and Table view

A switch in the gadget header lets you choose to display the chart or a table with the underlying data.

This option is available in the gadget’s main view when the dashboard is not in Edit mode.

Image — asset pipeline pending  
Dashboard Hub Time in Status configuration row

---

## Configuration

### Issue history

To improve the precision of your report, you can trim the history of your issues to filter out historical data within a specified timeframe. Select a before and after date to exclude data, ensuring that the time in status of relevant issues during that period is excluded from calculations.

Image — asset pipeline pending  
Dashboard Hub trim dates setting

### Format

You can display the time in three different formats: hours, days, or time-centric (w for weeks, d for days, h for hours, m for minutes).

### Measure

You can decide how to calculate the time in each status:

- **Mean**: The average of all the time spent in each status.
- **Sum**: The total sum of all the time spent in each status.
- **Max**: The maximum time spent in a status.
- **Min**: The minimum time spent in a status.

**Time in Status** is cumulative per status, and the total time is averaged across statuses.

**Lead time** counts the time from the moment a piece of work is in a *To Do* status until the moment that piece of work reaches a *Done* status. However, **Time in Status** doesn’t stop counting when that work reaches the *Done* status.

*Unassigned* is included as *None* in reports.

### Show statistics

You can select which statistics to display in the report. All available statistics are shown by default.

Image — asset pipeline pending  
Available statistics for the Time in Status gadget.

## Customizations

### Custom colors

The color picker allows you to select the color of each specific segment or value either by hexadecimal code, RGB, or our pre-defined 24-color palette (selected based on the right contrasts and tones).

Image — asset pipeline pending  
Dashboard Hub chart color picker

### Hide segments

Click the **Eye** icon to show or hide the corresponding segment in the chart.

### Reorder segments

You can drag any segment or value from the six dots on the left side of the segments and move it up or down to the correct place; the chart will be updated accordingly.

---

## Dashboards

This gadget is not included in any pre-defined dashboard.