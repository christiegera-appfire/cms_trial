# Board module reports

Using the Board module, you can generate reports at two levels

- Upper level – e.g., Program Increment or a Project phase
- Lower level – e.g., Iteration or a sub-phase

You can generate separate reports for each team and see the summary for all teams combined in the top row.

Click **Board** > **Reports view** to enable the reporting functionality. Under the **View** menu, you can change report type and aggregation settings.

Image — asset pipeline pending  
Screenshot of the Reports view in the Board module.

## Reporting using the full scope

When you enable the **Reports view**, charts will be generated for each timebox. But since some of your tasks might already have been planned at the lower level, they will not be included as source data. To capture the entire scope of the upper-level timebox, enable the **Show full scope** feature.

Use the **Show full scope** feature to generate reports for the whole PI, including the Iteration level.

Image — asset pipeline pending  
Screenshot of the Show full scope button in the Backlog tab in the Board module.

## Edit charts

After generating the chart, you can exclude different categories from it by clicking on the legend.

Image — asset pipeline pending  
Video of the report and its legend in the Board module.

## Chart types

### Pie chart

Pie charts show the percentage distribution across different categories defined as groups. Hover over a segment of a pie chart to display the details.

### Bar chart

Bar charts will adjust the scale depending on the values presented and show data source categories as bars. Hover over the bar to display a tooltip with details.

Image — asset pipeline pending  
Screenshot of the Reports type option in the Board module.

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

Image — asset pipeline pending  
Screenshot of the Work progress Aggregation type selected in the Board module.