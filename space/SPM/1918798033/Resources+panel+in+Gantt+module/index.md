# Resources panel in Gantt module

The **Resources panel** offers a user-friendly method to monitor the workload assigned to individuals and teams. By opening the panel, you can easily view each assignee's and team’s workload, which can be displayed in hours, man-days, percent, or Story Points, and is color-coded to reflect capacity.

Workload information is filter-specific, focusing solely on tasks visible in the current view. To customize tasks and analyze different situations, use quick filters or the search box.

While workload distribution is typically uniform within a task, you have the flexibility to adjust it in the Resources module. For more in-depth information, visit the [Workload contouring](https://appfire.atlassian.net/wiki/spaces/DLP/pages/297046379) page.

See the video about the Resources panel below.

## Enable Resources panel

To enable the Resources panel in the Gantt module:

1. Go to **View** > **Resource panel**.
2. The Resources panel appears at the bottom of the page.

See an interactive demo below.

<https://app.arcade.software/share/AMK3wsVnhy6gPqdUKVUg>

## Customize Resources panel

All panel settings are available above the panel:

- Workload - Individuals, Teams
- Effort mode - Original estimate, Remaining estimate, Story Points
- Display in - Hours, Man-days, Percent, Story Points
- Aggregations - Daily, Weekly, Monthly, Quarterly, Yearly, By timeboxes
- Switch to Resources - selec this option to switch to the Resources module

Image — asset pipeline pending  
resources-panel-options.png

### Resize

You can resize the panel by clicking and dragging the line between the panel and the Gantt module.

### Workload details dialog

Thanks to the workload details dialog, you can better understand what data is presented in the panel.

Click a colored tile to open the dialog:

Image — asset pipeline pending  
Screenshot of the Workload details window in the Gantt module.

### Individual and team capacity

You can switch between the individual’s and the team’s capacity.

Image — asset pipeline pending  
resources-panel-individuals.png

### Effort modes

The general rule is that effort is evenly distributed over the duration period. You can switch between three effort modes.

See the table to learn more about each mode.

| **Effort mode** | **Description** |
| --- | --- |
| Original Estimate | Use this mode during the planning phase, as the Original Estimate of time tracking is used, and it is assumed that assignees did not start logging work at this point. |
| Remaining Estimate | Use this mode to monitor the project's execution. In this case, the Remaining Estimate of time tracking is used. The remaining effort is evenly distributed starting from the current date.  In this mode, the Remaining duration is evenly distributed over the remaining task duration, starting from the current date, and the Spent time is evenly distributed over the past duration. |
| Story Points | This mode monitors the project’s execution in Story Points. To use this mode, ensure the story points value has been specified for tasks. |

Image — asset pipeline pending  
resources-panel-effort-modes.png

### Display settings

The capacity can be displayed in:

- Hours
- Man-days
- Percent (the ratio of workload to capacity, expressed as a percentage)
- Story Points

The available display settings depend on the selected effort mode. Not all display settings are available for every effort mode.

Image — asset pipeline pending  
resources-module-time.png

### Aggregations

Display the workload as aggregated values in the following intervals:

- Daily
- Weekly (weeks count starting from Monday through Sunday)
- Monthly
- Quarterly
- Yearly
- By timeboxes

Image — asset pipeline pending  
resources-module-weekly.png

If a box contains multiple levels of timeboxes, you can choose which level is used to calculate the aggregations. Click a timebox name above the Gantt chart to view the aggregations calculated only for that specific timebox level.

Image — asset pipeline pending  
resources-panel-levels.png

By default, the longest aggregation is yearly. However, in a portfolio box, you can have timeboxes that are own-scope boxes, which can span longer than one year. This lets you achieve aggregations beyond a single year, covering the full date range of the timebox and enabling long-term planning.

Image — asset pipeline pending  
tasks-longer-than-year.png

### Switch to the Resources module

Click the **Switch to Resources** button to be redirected to the Resources module.

Image — asset pipeline pending  
switch-to-resources.png

## Workload vs capacity thresholds

The same rules for calculating and [displaying resources workload](https://appfire.atlassian.net/wiki/spaces/DLP/pages/298028177) apply to the Resources panel in the Gantt module as in the Resources module.

Factors such as issue type (for example, an epic) and issue relationships (links, dependencies) have no impact on resource workload and capacity.

Image — asset pipeline pending  
overloaded-resources.png

### Coloring rules

The coloring thresholds can differ between teams and individuals.

The coloring settings are defined on the **Administration** > **Box types** > **click on a selected box type** > **Resources** >[**Coloring rules**](/cms_trial/space/SPM/1918799470/Resource+coloring+rules/) page.

## Capacity = 0

To learn more about the capacity calculation, see the [Capacity](/cms_trial/space/SPM/1918765081/Capacity+calculation/) page.

See the example

The example below shows that a resource is overloaded, but you can't see why. To find out the workload details, go to the Resources module and check the workload of the assigned tasks.

In the example below:

- Resource (Christopher) is absent for a whole week (11th to 15th of October)
- For a task that falls only on the days he is absent, capacity has been evenly distributed
- For a task that falls partially on his workdays and partially on the absent days, the workload is distributed only on the days he works (has a capacity).

When the total availability of a resource exceeds 100%, a warning is displayed.

Image — asset pipeline pending  
resources-panel-warning.png