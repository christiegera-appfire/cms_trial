# Aggregations

## Aggregations in the Resources module

To learn more about aggregating data in the Resources module, see the [Navigation and interface (Resources)](/cms_trial/space/SPM/1918504016/Navigation+and+interface+(Resources)/) page.

## Aggregations in the Board module

**Aggregation** will help you plan and monitor the execution of your timeboxes (like PIs and Sprints). You can also use past data to analyze your teams' performance.

You have various indicators and aggregations available. Once enabled, progress bars will appear in your timeboxes.

The indicators displayed at the team and unassigned levels include data relevant to a selected team or the unassigned row only. Each timebox header displays the aggregated data.

### Enable aggregation

Click **View** > **Aggregation** from the upper menu and select the type and aggregation method.

Image — asset pipeline pending  
Screenshot of the Aggregation option in the Board module.

### Aggregation types

The table below shows different settings and formulas you can apply to your board.

| **Aggregation type** | **Aggregate by** | **Formula** | **Screenshot** |
| --- | --- | --- | --- |
| None | - | - | - |
| Work progress | Story Points (SPs) | Sums SPs of tasks with the "Done" status / A sum of SPs of all tasks in the box scope. | Image — asset pipeline pending contentId-1918666880 |
| Tasks | Counts tasks with the "Done" status / Counts all tasks in the box scope. | Image — asset pipeline pending contentId-1918666880 |
| Time spent (TS) | Sums Time Spent on all tasks in the box scope /  A sum of (Time Spent + Remaining Estimate) of all tasks in the box scope. | Image — asset pipeline pending contentId-1918666880 |
| Capacity allocation | Original estimate | Sums SPs of all tasks / Expresses box capacity in SPs. | Image — asset pipeline pending image-20260728-072058.png |
| Remaining estimate (RE) | Sums RE of all tasks / A total box capacity. | Image — asset pipeline pending contentId-1918666880 |
| Story points | Sums SPs of all tasks / Box capacity in SPs. | Image — asset pipeline pending contentId-1918666880 |

Once you enable the duration-based values (Original estimate, Remaining estimate, or Time spent), you can choose to display your aggregations in the following formats (units):

- Standard format,
- Days,
- Hours.

Image — asset pipeline pending  
Screenshot of the Aggregation option in the Board module.

### Overallocation warnings

The overallocation warnings help you and your team avoid overcommitting during planning. If allocation exceeds the team's capacity, you'll see a warning (!) and the progress bar will turn red to show overallocation.

Image — asset pipeline pending  
Screenshot of the Task warnings option enabled in the Board module.