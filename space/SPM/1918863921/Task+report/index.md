# Task report

Task reports provide basic statistics, such as counting tasks in specific categories or summing the values of numeric fields on tasks.

You cannot see a report if it includes tasks you do not have access to.

There are three types of task report visualization:

- Pie chart
- Column chart
- Tree view

To change the current view, click one of the view buttons on the chart.

Image — asset pipeline pending  
Task reports in the Reports module.

## **Report configuration**

| **Element** | **Description** |
| --- | --- |
| **Name** | The report name is displayed in the header of each report. |
| **Chart type** | The visualization is presented by default after refreshing the page:   - Column chart - Pie chart - Tree view |
| **Formula** | - **Task count** – the number of tasks in chosen categories, e.g., the number of tasks with the "To do" status - **Field sum** – the sum of the selected 'Number' field values in a given category, e.g., the sum of all Story Points for tasks with the "To do" status - **Time-type field**- the sum of the "Time-type" field values, e.g. sum of the fields such as "Original estimate", "Remaining Estimate", "Time spent"   Depending on the count strategy, some fields may be unavailable for a given formula  (for example, task count would make no sense for a story points field; field sum would make no sense for a status field, etc.). |
| **Group by** | Data presented can be grouped into different fields (up to four levels). It is possible to use fields from a task source (such as Jira and Trello) and/or built-in fields.  You can group by the **Number** type fields (for example, Duration Calendar Days, Task Progress, Time Tracking Progress).  Image — asset pipeline pending edit-report.png |
| **Date filter** | Only data that fits within the selected time frame is part of the report.  Examples:   - If you set the filter to Created date between March 1 and March 31, you'll get the sum of Story Points only from tasks created in March. - If you set the filter to Resolved date between April 1 and April 30, you can generate a "Task count" report showing how many Bugs were closed in April.   Without the date filter, you will get the count or sum from all tasks. |
| **Narrow down** | Use JQL to filter data for customized reports.  Examples:   - Create a report focusing on Story Point burndown in open sprints with the following settings:  Image — asset pipeline pending report-configuration-narrow.png - Create a report focusing on time logged by users in the current month:   Image — asset pipeline pending report-narrow-down.png  Create a report focusing on open, high-priority bugs in team Alpha grouped by status:  Image — asset pipeline pending report-configuration-narrow-2.png |

### Creating a multi-level report

The **Group by**option allows you to break down data without the need to create multi-level reports.

In the example below:

- First, data is grouped by Assignee,
- Next, each chunk is further broken down by Status,

  Image — asset pipeline pending  
  edit-report-2.png

  Image — asset pipeline pending  
  status-per-assignee-2.png

When you click on a data chunk, you go to the level below.

### **Navigating between Group by levels (with breadcrumbs)**

The chart shows data from the **Group by** level that you are on. You can click on a chart (on a particular data slice) to go to a lower level.

Breadcrumbs can be used to navigate back to a higher level of grouping.

Image — asset pipeline pending  
status-per-assignee-assignee.png