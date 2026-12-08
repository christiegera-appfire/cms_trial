# Aggregations

## Aggregations in the Resources module

To learn more about aggregating data in the Resources module, see the [Navigation and interface (Resources)](/cms_trial/space/SPM/1918504016/Navigation+and+interface+(Resources)/) page.

## Aggregations in the Board module

**Aggregation** will help you plan and monitor the execution of your timeboxes (like PIs and Sprints). You can also use past data to analyze your teams' performance.

You have various indicators and aggregations available. Once enabled, progress bars will appear in your timeboxes.

The indicators displayed at the team and unassigned levels include data relevant to a selected team or the unassigned row only. Each timebox header displays the aggregated data.

### Enable aggregation

Click **View** > **Aggregation** from the upper menu and select the type and aggregation method.

![Screenshot of the Aggregation option in the Board module.](/cms_trial/assets/be860b05-a8b5-4f3b-80ca-216b59bd4585.png)

### Aggregation types

The table below shows different settings and formulas you can apply to your board.

| **Aggregation type** | **Aggregate by** | **Formula** | **Screenshot** |
| --- | --- | --- | --- |
| None | - | - | - |
| Work progress | Story Points (SPs) | Sums SPs of tasks with the "Done" status / A sum of SPs of all tasks in the box scope. | contentId-1918666880 |
| Tasks | Counts tasks with the "Done" status / Counts all tasks in the box scope. | contentId-1918666880 |
| Time spent (TS) | Sums Time Spent on all tasks in the box scope /  A sum of (Time Spent + Remaining Estimate) of all tasks in the box scope. | contentId-1918666880 |
| Capacity allocation | Original estimate | Sums SPs of all tasks / Expresses box capacity in SPs. | image-20260728-072058.png |
| Remaining estimate (RE) | Sums RE of all tasks / A total box capacity. | contentId-1918666880 |
| Story points | Sums SPs of all tasks / Box capacity in SPs. | contentId-1918666880 |

Once you enable the duration-based values (Original estimate, Remaining estimate, or Time spent), you can choose to display your aggregations in the following formats (units):

- Standard format,
- Days,
- Hours.

![Screenshot of the Aggregation option in the Board module.](/cms_trial/assets/2da0c470-0548-480f-86e0-255a22071829.png)

### Overallocation warnings

The overallocation warnings help you and your team avoid overcommitting during planning. If allocation exceeds the team's capacity, you'll see a warning (!) and the progress bar will turn red to show overallocation.

![Screenshot of the Task warnings option enabled in the Board module.](/cms_trial/assets/e27cb9e3-06bb-426d-b81e-12936caa505a.png)