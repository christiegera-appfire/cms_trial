# Add rich filter statistics gadgets to your dashboard

By the end of this tutorial, you will be able to configure and use Rich Filter Statistics gadgets and control the displayed data with a Rich Filter Controller gadget.

Image — asset pipeline pending  
Dashboard with Rich Filter Statistics gadgets and a Rich Filter Controller gadget displaying filtered data.

For this tutorial, you need to have already created:

- a rich filter with at least one smart filter
- a dashboard with one Rich Filter Controller gadget and at least one Rich Filter Filter Results gadget based on your rich filter.

We have used the dashboard we worked with in [the previous tutorial](/cms_trial/space/RFCDOC/783941961/Add+smart+filters+and+smart+columns+to+your+dashboard/).

## Add Rich Filter Statistics gadgets

1. Open the dashboard based on your rich filter, or [build a new one](/cms_trial/space/RFCDOC/783941937/Build+a+simple+interactive+Jira+dashboard/). Add two **Rich Filter Statistics** gadgets to the dashboard.   
   We have used the **Right sidebar** layout and added gadgets directly to the empty column on the right by clicking the **add a new gadget** link in the middle of the column.

   Image — asset pipeline pending  
   Dashboard layout changed to Right sidebar with two Rich Filter Statistics gadgets added in the right column.

In the *Add a Gadget* dialog, simply type “rich” in the **Search** field to easily find the gadgets provided by the Rich Filters for Jira Dashboards app.

1. Click the **Add** button twice to add two Rich Filter Statistics gadgets.

   Image — asset pipeline pending  
   Add button dialog in Rich Filters for Jira Dashboards for adding Rich Filter Statistics gadgets.
2. Select your rich filter in the configuration form of the first Rich Filter Statistics gadget.

   Image — asset pipeline pending  
   Configuration form for Rich Filter Statistics gadget with rich filter selection dropdown.
3. Let's suppose we need to exclude canceled issues from the statistics. The gadget should work only with non-canceled issues, which in our case means issues with no resolution or a Fixed or Done resolution. To achieve this, type the JQL `resolution in (EMPTY, Fixed, Done)` in the **Working Query** field.

   Image — asset pipeline pending  
   Working Query configuration field in Rich Filter Statistics gadget for excluding canceled issues.
4. Select **Assignee** as **Statistic type**, and click **Submit**.

   Image — asset pipeline pending  
   Rich Filter Statistics gadget configuration form with Assignee selected as the Statistic type.
5. Rename the gadget as *Not Cancelled - Statistics by Assignee*. The gadget displays the Issue Count and the sum of the Story Points for each assignee, excluding the canceled issues.

   Image — asset pipeline pending  
   Rich Filter Statistics gadget displaying Issue Count and Story Points grouped by assignee.
6. You can click the header of any column to sort the rows by the values in that column (clicking the same header again reverses the sort order).

   Image — asset pipeline pending  
   Rich Filter Statistics gadget with clickable column headers for sorting data rows.
7. Select your rich filter in the configuration form of the second Rich Filter Statistics gadget. In the **Statistic type** options, you'll notice that the smart filters configured in the selected rich filter are available. Select the **Warnings** smart filter as *Statistic type*.

   Image — asset pipeline pending  
   Rich Filter Statistics gadget configuration form showing statistic type options for a selected rich filter.
8. Add **Issue Count** to the list of **Values**, then click **Submit**.   
   The gadget displays the Issue Count for each clause of the smart filter.

   Image — asset pipeline pending  
   Rich Filter Statistics gadget displaying Issue Count values for each clause of a smart filter.

By combining Rich Filter Statistics gadgets with smart filters you can cover a very wide range of complex and specific statistics use cases.

1. If you activate quick filters in the Rich Filter Controller gadget (any combination of static, dynamic, and smart filters), the other gadgets on the dashboard that use the same rich filter update to show only issues that satisfy the active quick filters. If a gadget has a JQL filtering condition defined in the Working Query, this condition is also applied to that gadget.

   Image — asset pipeline pending  
   Rich Filters for Jira Dashboards dashboard with multiple gadgets updating after quick filters are activated in the.

## Use quick charts in Rich Filter Statistics gadgets

In addition to the default table view, the Rich Filter Statistics gadget provides a **quick** **chart view**. We call these charts quick charts because they are directly available on gadgets without requiring any specific configuration. Let's see how they work in your dashboard's first Rich Filter Statistics gadget.

Click the **Chart** (▢) icon at the bottom right of the gadget.

Image — asset pipeline pending  
Chart icon button at the bottom right of a Rich Filter Statistics gadget to switch chart types.

1. A donut chart of Issue Count by Assignee is displayed. The chart type selector at the bottom of the gadget lets you switch to any of the available chart types. Let's switch to the **Bar chart**.

   Image — asset pipeline pending  
   Donut chart in Rich Filter Statistics gadget showing Issue Count by Assignee with chart type selector.
2. A second selector at the bottom of the gadget lets you switch between its values (columns). Let's switch to **Story Points**.

   Image — asset pipeline pending  
   Chart value selector at bottom of Rich Filter Statistics gadget switched to Story Points.
3. You can hold the pointer over the bars to see a tooltip with details.

   Image — asset pipeline pending  
   Bar chart in Rich Filter Statistics gadget with tooltip showing detailed information on hover.
4. Enable **Show values** in the **Three-dot menu** (▢) to display numeric values directly on the chart when space allows.

   Image — asset pipeline pending  
   Rich Filters for Jira Dashboards chart with numeric values displayed on bars.
5. You can switch back to the table view at any moment by clicking the **Table** (▢) icon at the bottom right of the gadget.

   Image — asset pipeline pending  
   Rich Filters gadget showing table icon control at bottom right to switch from chart view.

   The slices or bars are displayed in the same order as the table. To change the order, switch to the table view, change the sort order by clicking on the column header, and then switch back to the chart view.

### See also

[Configuring Smart Filters](/cms_trial/space/RFCDOC/783941713/Configure+smart+filters/)

[Rich Filter Statistics gadget](/cms_trial/space/RFCDOC/783941781/The+Rich+Filter+Statistics+Gadget/)

[Add Rich Filter Two-Dimensional Statistics gadgets to your dashboard](/cms_trial/space/RFCDOC/783941975/Add+rich+filter+two+dimensional+statistics+gadgets+to+your+dashboard/).