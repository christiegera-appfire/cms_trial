# Add dynamic filtering to your dashboard

We've already seen how to [use](/cms_trial/space/RFCDOC/783941937/Build+a+simple+interactive+Jira+dashboard/) [*static filters*](/cms_trial/space/RFCDOC/783941937/Build+a+simple+interactive+Jira+dashboard/) [to build dashboards](/cms_trial/space/RFCDOC/783941937/Build+a+simple+interactive+Jira+dashboard/) in which users can rapidly find the issues they are looking for. We'll now focus on another filtering mechanism that is better suited for use cases, such as filtering by one or several user-selected assignees, statuses, labels, etc. By the end of this tutorial, you can add (to Rich Filter Controller gadgets) drop-down buttons (dynamic filters), which allow you to filter by such option fields.

Image — asset pipeline pending  
Rich Filters for Jira Dashboards static filter interface for filtering issues by assignee.

For this tutorial, you need to have already created:

- a *Rich Filter*
- a dashboard with one *Rich Filter Controller* gadget and at least one *Rich Filter Filter Results* gadget based on your Rich Filter.

We have used the dashboard we worked with in [the previous tutorial](/cms_trial/space/RFCDOC/783941950/Use+working+queries+in+your+dashboard/).

## Add dynamic filters

1. Open the configuration page of your *Rich filter* as described in the [first tutorial](/cms_trial/space/RFCDOC/783941927/Create+and+access+rich+filters/).
2. Click the *Dynamic Filters* tab.
3. Add new *Dynamic Filters* based on Assignee, Priority, Status, Labels, and Resolution.

   Image — asset pipeline pending  
   Rich Filters gadget with dynamic filter options for Assignee, Priority, Status, Labels, and Resolution.
4. Open (or refresh) the dashboard based on your rich filter or build a new one. The Rich Filter Controller gadget now displays the dynamic filters you added in the previous step.

   Image — asset pipeline pending  
   Rich Filter Controller gadget displaying dynamic filters ready to apply to dashboard results.

   If you select options in any dynamic filter and then click **Apply**, the other gadgets in the dashboard that are based on the same rich filter will be updated to display only the issues that satisfy the selected criteria.

   Image — asset pipeline pending  
   Rich Filters for Jira Dashboards results after Priority dynamic filter applied and dashboard updated.

   [Unmapped macro: legacy-content — no content to fall back on]

   You can deactivate all the active filters of the *Rich Filter Controller* gadget by clicking on the X at the bottom right.

   Image — asset pipeline pending  
   Rich Filter Controller gadget with X button at bottom right to clear all active filters.

In the rich filter configuration, you can change the order of the dynamic filters. In each Rich Filter Controller gadget, you can use this default order or customize the list of filters to be displayed by selecting the ones you want and placing them in the order you want.

## See also

[Configure Dynamic Filters](/cms_trial/space/RFCDOC/783941707/Configure+dynamic+filters/).

[Add smart filters and smart columns to your dashboard](/cms_trial/space/RFCDOC/783941961/Add+smart+filters+and+smart+columns+to+your+dashboard/).