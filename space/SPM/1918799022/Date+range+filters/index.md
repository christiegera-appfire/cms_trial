# Date range filters

You can use the date range filters to show Jira work items, BigPicture tasks, or boxes scheduled in a specified period of time.

You can find the date range filters in the following modules:

- **Overview**  
  When you filter by the date range using the Overview module, the box start and end dates will be used (tasks' dates are not relevant).
- **Gantt**
- **Risks**

When you filter by the date range using the Gantt or the Risks modules, the start and end dates of tasks presented on the timeline will be used.

The date range filter affects only the module in which you have applied it.

![Screenshot of the date range filter in the Gantt module.](/cms_trial/assets/29ba469d-383c-4293-a13e-3f2d6ec1accf.png)

## Filter by dates in the Overview module

Use the calendar picker to set the preferred date range to check all the boxes assigned. Use the **Clear** button to clear the chosen date range. The **Today** button opens the current month in the calendar.

![Screenshot of the date range filter in the Overview module. ](/cms_trial/assets/7abac2cd-c1d5-4063-97c7-7b7e78f9d8c4.png)

## Filter by dates in the Gantt and Risks modules

- Filtering is available for tasks visible on the timeline.
- The position on the timeline determines the configured field mapping. The start/end dates are not related to Jira fields.
- If any part of the box/task duration fits between start/end date filters, a task is found (partial overlap is sufficient).
- Using only the start date means everything from that date onwards meets the criteria (once again, the partial overlap is sufficient).
- Using only the end date means everything preceding that date meets the criteria (once again, the partial overlap is sufficient).

When you apply a filter, all tasks scheduled beyond the defined period will be filtered out.

Your filter remains active even when you switch to a different module or return to the box. Remember to clear the filter to see all tasks/boxes once again.