# Add rich filter flexi charts gadgets to your dashboard

By the end of this tutorial, you will be able to configure and use *Rich Filter Flexi Charts* gadgets and to control the displayed data with a *Rich Filter Controller* gadget.

Image — asset pipeline pending  
Dashboard layout with Rich Filter Flexi Charts gadgets and Controller gadget configured.

For this tutorial, you need to already have created:

- a *rich filter*
- a dashboard with one *Rich Filter Controller* gadget based on your *rich filter*.

We have used the dashboard we worked with in [the previous tutorial](/cms_trial/space/RFCDOC/783941975/Add+rich+filter+two+dimensional+statistics+gadgets+to+your+dashboard/).

## Add Rich Filter Flexi Charts gadgets

1. Open the dashboard based on your rich filter or build a new one. Click the **Add gadget** button at the top right of the screen to add two **Rich Filter Flexi Charts** gadgets to the dashboard.

   Image — asset pipeline pending  
   Dashboard Add gadget button location at the top right.

   Click twice on the *Add* button to add two *Rich Filter Flexi Charts* gadgets.

   Image — asset pipeline pending  
   Add button dialog for selecting Rich Filter Flexi Charts gadgets.

   The gadgets will be added to the left column of the dashboard. Move them to the top of the right column (sidebar), using drag & drop, if you want to have the same layout as in our example.
2. In the configuration form of the first gadget select your *rich filter*.

   Image — asset pipeline pending  
   Rich Filter Flexi Charts gadget configuration form with rich filter dropdown.
3. Configure the gadget:

   1. Leave **Donut** as the **Chart type** (the default option).
   2. Select **Priority** as the **Statistic type**
   3. Select **Story Points** as the **Value**
   4. Click **Submit**

      Image — asset pipeline pending  
      Rich Filter Flexi Charts gadget configuration showing donut chart and Submit button.

      The gadget displays a *donut chart* with the sum of the *Story Points* broken down by *Priority*.

      Image — asset pipeline pending  
      Donut chart displaying story points by priority in Rich Filters for Jira Dashboards.
4. In the second gadget's configuration form, select your *rich filter*. Select *Clustered Bar* as *Chart type*, *Status* as *Statistic type* for the *Primary breakdown*, *Priority* as *Statistic type* for the *Secondary breakdown*, and *Original estimate* as *Value*, then click on *Submit*.

   Image — asset pipeline pending  
   Clustered bar chart configuration form with breakdown options selected.

   The gadget displays a *clustered bar chart* with the sum of the *Original estimate* broken down by *Status* and *Priority*.

   Image — asset pipeline pending  
   Clustered bar chart showing original estimate broken down by status and priority.
5. As always, if you activate *quick filters* in the *Rich Filter Controller* gadget (any combination of *static*, *dynamic*, and smart filters), the other gadgets in the dashboard based on the same rich filter will be updated to use only the issues that satisfy the active *quick filters*.

In addition to statistics based on issue fields, the *Rich Filter Flexi Charts* gadget can also display statistics based on *smart filters*. We've seen an example of statistics based on a *smart filter* in the tutorial [Add Rich Filter statistics gadgets to your dashboard](/cms_trial/space/RFCDOC/783941968/Add+rich+filter+statistics+gadgets+to+your+dashboard/).

## See also

[Rich Filter Flexi Charts Gadgets](/cms_trial/space/RFCDOC/783941863/The+Rich+Filter+Flexi+Charts+Gadget/)