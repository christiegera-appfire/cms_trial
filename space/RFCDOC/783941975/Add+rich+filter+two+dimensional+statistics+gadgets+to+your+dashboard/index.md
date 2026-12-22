# Add rich filter two dimensional statistics gadgets to your dashboard

By the end of this tutorial, you will be able to configure and use Rich Filter Two-Dimensional Statistics gadgets and control the displayed data with a Rich Filter Controller gadget.

Image — asset pipeline pending  
Rich Filter Two-Dimensional Statistics gadgets on a dashboard with controller gadget.

For this tutorial, you need to have already created:

1. a *rich filter*
2. a dashboard with one *Rich Filter Controller* gadget based on your *rich filter*.

We have used the dashboard we worked with in [the previous tutorial](/cms_trial/space/RFCDOC/783941968/Add+rich+filter+statistics+gadgets+to+your+dashboard/).

## Add Rich Filter Two Dimensional Statistics gadgets

1. Open the dashboard based on your rich filter or [build a new one](/cms_trial/space/RFCDOC/783941937/Build+a+simple+interactive+Jira+dashboard/). Add one *Rich Filter Two Dimensional Statistics*gadget to the dashboard by clicking the *Add gadget* button at the top right of the screen.

   Image — asset pipeline pending  
   Add gadget button at the top right of a Rich Filters dashboard.
2. To add one *Rich Filter Two-Dimensional Statistics* gadget, click **Add**.

   Image — asset pipeline pending  
   Rich Filter Two-Dimensional Statistics gadget dialog with Add button.

   The gadget will be added to the left column of the dashboard. If you want the same layout as in our example, you can move it to the top of the right column (sidebar) using drag and drop.
3. In the configuration form of the gadget, select your *rich filter*.

   Image — asset pipeline pending  
   Rich filter selection dropdown in Two-Dimensional Statistics gadget configuration.
4. Select Status as the Statistic type for the Horizontal breakdown, Priority as the Statistic type for the Vertical breakdown, and Story Points as the Value, then click **Submit**.

   Image — asset pipeline pending  
   Statistics configuration form in Rich Filters for Jira Dashboards with Status, Priority, and Story Points.

   The gadget displays the sum of the *Story Points* broken down by *Status* and *Priority*.

   Image — asset pipeline pending  
   Rich Filters for Jira Dashboards gadget displaying Story Points totaled by Status and Priority in a two-dimensional table.
5. You can sort the data by the values of any column or row (including the totals) by clicking on the icon at the right of the header (clicking again on the same icon will the sort order). You can return to the initial order by clicking on the sort icon (▢ ) at the right of the top left cell of the table (the *Priority* header in our case) and selecting **Reset sort order**.

   Image — asset pipeline pending  
   Two-dimensional statistics gadget with sort icon visible in the column header to reorder data by Open values.
6. As always, if you activate *quick filters in the Rich Filter Controller gadget (any combination of static, dynamic, and smart filters), the other gadgets in the dashboard, which are based on the same rich filter, will be updated to use only the issues that satisfy the active quick filters*. In the example below, we have activated the clause *Top Priority* of the smart filter *Warnings* (this clause has the JQL condition `priority in (1, 2) AND status = Open`).

   Image — asset pipeline pending  
   Dashboard with Rich Filters Controller gadget showing top priority quick filter applied to statistics gadgets below.

## Use quick charts in Rich Filter Two Dimensional Statistics gadgets

In addition to the default *table view*, the *Rich Filter Two-Dimensional Statistics* gadget provides a *chart view*. We call these charts *quick charts* because they are directly available on gadgets without requiring any specific configuration. Let's see how they work in our gadgets.

1. Click the **Chart** (▢) icon at the bottom right of the gadget.

   Image — asset pipeline pending  
   Chart icon button at the bottom right of a Rich Filters for Jira Dashboards two-dimensional statistics gadget.
2. A *clustered bar chart* of *Story Points* by *Status* and *Priority* is displayed. The chart type selector at the bottom of the gadget lets you switch to a *stacked bar chart*.

   Image — asset pipeline pending  
   Clustered bar chart in Rich Filters for Jira Dashboards showing Story Points by Status and Priority with chart type selector.
3. You can click the **swap** icon (<>) to swap the two breakdowns.

   Image — asset pipeline pending  
   Swap icon between two breakdowns in a Rich Filters for Jira Dashboards chart to reverse Status and Priority order.
4. The *Story Points* are broken down first by *Priority* and then by *Status*. You can hover over the bars or slices to see a detailed tooltip.

   Image — asset pipeline pending  
   Stacked bar chart in Rich Filters for Jira Dashboards with Story Points broken down by Priority then Status, showing data.
5. You can switch back to the table view at any moment by clicking on the table icon at the bottom right of the gadget.

In addition to statistics based on issue fields, the *Rich Filter Two-Dimensional Statistics* gadget can also display statistics based on *smart filters*. In the previous tutorial, we've seen an example of statistics based on a smart filter.

### See also

[Rich Filter Two-Dimensional Statistics](/cms_trial/space/RFCDOC/783941803/The+Rich+Filter+Two+Dimensional+Statistics+Gadget/)

[Add Rich Filter Flexi Charts gadgets to your dashboard](/cms_trial/space/RFCDOC/783941981/Add+rich+filter+flexi+charts+gadgets+to+your+dashboard/)