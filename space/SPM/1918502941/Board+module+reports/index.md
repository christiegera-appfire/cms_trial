# Board module reports

Using the Board module, you can generate reports at two levels

- Upper level – e.g., Program Increment or a Project phase
- Lower level – e.g., Iteration or a sub-phase

You can generate separate reports for each team and see the summary for all teams combined in the top row.

Click **Board** > **Reports view** to enable the reporting functionality. Under the **View** menu, you can change report type and aggregation settings.

![Screenshot of the Reports view in the Board module. ](/cms_trial/assets/e28cf9e2-e001-4262-860b-fa724689c27c.png)

## Reporting using the full scope

When you enable the **Reports view**, charts will be generated for each timebox. But since some of your tasks might already have been planned at the lower level, they will not be included as source data. To capture the entire scope of the upper-level timebox, enable the **Show full scope** feature.

Use the **Show full scope** feature to generate reports for the whole PI, including the Iteration level.

![Screenshot of the Show full scope button in the Backlog tab in the Board module.](/cms_trial/assets/73690a64-2bf6-49a9-871a-8da4995a363b.png)

## Edit charts

After generating the chart, you can exclude different categories from it by clicking on the legend.

![Video of the report and its legend in the Board module.](/cms_trial/assets/367dfa15-2b70-4ce1-ae51-1b432d29be2b.mp4)

## Chart types

### Pie chart

Pie charts show the percentage distribution across different categories defined as groups. Hover over a segment of a pie chart to display the details.

### Bar chart

Bar charts will adjust the scale depending on the values presented and show data source categories as bars. Hover over the bar to display a tooltip with details.

![Screenshot of the Reports type option in the Board module.](/cms_trial/assets/ab362a8c-b9f7-4aa0-8f5e-ae74dae94e4e.png)

## Data source

You can select Tasks or Capacities as the data source for your charts. Tasks include additional counting and grouping options listed below.

### Capacities

Generate charts based on the capacities resulting from workload, holiday, and absence plans. Capacity can be expressed using story points or man-days.

### Tasks

Generate charts based on the number of tasks presented on the Board. This option allows further grouping of tasks and counting all available units.  
When you select the tasks as a data source, you can group data by:

- Status
- Assignee
- Priority
- Status category

And count data by the number of:

- Tasks
- Story Points
- Remaining Estimate
- Original Estimate
- Man-days

## Troubleshooting

### Report information

Reports are generated correctly **only when** **all the information is available.**

For example:

- If reports are based on Story Points, the tasks must have a Story Point value assigned to them.
- If reports are based on capacities, the teams must have a capacity value (teams must have members, and the availability of the members has to be above zero)

### Work progress

Work progress depends on the [Aggregation](/cms_trial/space/SPM/1918666880/Aggregations/) settings.

![Screenshot of the Work progress Aggregation type selected in the Board module. ](/cms_trial/assets/dc636e33-5537-498d-a13e-40d8c936c1e6.png)