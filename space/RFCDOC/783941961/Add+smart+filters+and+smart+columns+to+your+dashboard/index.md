# Add smart filters and smart columns to your dashboard

**Smart filters** are another type of filter you can define in *Rich Filters* and use in dashboards. By the end of this tutorial, you can add (to Rich Filter Controller gadgets) drop-down buttons that allow you to filter issues by the criteria you have defined. You will also be able to display (in *Rich Filter Results* gadgets) computed columns (we call these *smart columns*) based on the same criteria.

Image — asset pipeline pending  
Rich Filters for Jira Dashboards controller showing smart filter drop-down buttons applied to gadget.

For this tutorial, you need to have already created:

- a *Rich Filter*
- a dashboard with one *Rich Filter Controller* gadget and at least one *Rich Filter Filter Results* gadget based on your *Rich Filter*.

We have used the dashboard we worked with in [the previous tutorial](/cms_trial/space/RFCDOC/783941954/Add+dynamic+filtering+to+your+dashboard/).

On this page:

1. [Add smart filters](/cms_trial/space/RFCDOC/783941961/Add+smart+filters+and+smart+columns+to+your+dashboard/)
2. [Add smart columns](/cms_trial/space/RFCDOC/783941961/Add+smart+filters+and+smart+columns+to+your+dashboard/)

## Add smart filters

1. Open the configuration page of your *Fich filter* as described in the [first tutorial](/cms_trial/space/RFCDOC/783941927/Create+and+access+rich+filters/).
2. Click the **Smart Filters** tab.

   Image — asset pipeline pending  
   Rich Filters Smart Filters tab selected showing available smart filters.
3. To create a new smart filter named `Warnings`, click **Create smart filter,**  enter the name in the dialog box, and click **Create**.

   Image — asset pipeline pending  
   Create smart filter dialog box with Warnings name entry field.
4. Add the three clauses below by clicking **Create smart clause**button at the top right of the screen and entering the name and the JQL in the dialog box for each clause.

| Name | JQL |
| --- | --- |
| Top Priority | `priority in (1,2) and status = Open` |
| Past Due Date | `duedate < now() and status != Closed` |
| No Due Date | `duedate = EMPTY and status not in (Resolved, Closed)` |

Image — asset pipeline pending  
Smart clause configuration showing JQL condition for empty due date and resolved status.

Image — asset pipeline pending  
Smart clause editor with JQL expression for filtering unresolved issues without due dates.

1. Change the colors of the *smart clauses* as shown below:

   Image — asset pipeline pending  
   Smart clause color customization interface with multiple color options applied to clauses.

1. Open (or refresh) the dashboard based on your rich filter or build a new one. The Rich Filter Controller gadget displays the smart filter containing the three options you have configured.

Image — asset pipeline pending  
Rich Filter Controller gadget showing Warnings smart filter with three selectable filter options.

If you select options in the *smart filter* and then click **Apply**, the other gadgets in the dashboard based on the same rich filter will be updated to display only the issues that satisfy the JQL conditions of the selected options (the JQL conditions are ORed if more than one option is selected).

## Add smart columns

1. Open the configuration page of your *Rich filter* and click the **Views** tab.
2. In the *Requester* view, you'll notice that it is now possible to add the *smart filter* to be displayed as a computed column (we call this a *smart column*). Add the **Warnings** smart column to the view.

   Image — asset pipeline pending  
   Requester view in Rich Filters for Jira Dashboards showing option to add Warnings as a smart column.
3. Refresh the dashboard. You'll notice that the *Requester* view of the *Rich Filter Results* gadget now has a new column with the header *Warnings*, displaying labels in colored rectangles for the corresponding issues, as configured in the *smart filter clauses*.

   Image — asset pipeline pending  
   Rich Filter Results gadget with Warnings smart column displaying colored label rectangles for issues.
4. Go back to the *Smart Filters* section of your *rich filter* configuration page. Create a new *smart filter* called `Risk` and add a clause with the name `On` and the JQL `priority in (1,2) AND assignee is EMPTY.`

   Image — asset pipeline pending  
   Risk smart filter configuration with JQL clause in Rich Filters for Jira Dashboards.
5. Go to the *Views* of your *rich filter*. In the *Delivery* view, add the smart column *Risk* that you have just created.
6. Drag & drop the *Risk* smart column after the *Priority* column. 

   Image — asset pipeline pending  
   Rich Filter Results gadget with Risk smart column being dragged after the Priority column.
7. To edit the *Risk* smart column, click the **Edit** (▢) icon.

   Image — asset pipeline pending  
   Edit icon next to a Risk smart column in Rich Filters for Jira Dashboards Results gadget.
8. To make this column as compact as possible, make sure you select:

   1. For **Column heading**,the **Smart filter initials** option
   2. For **Display as**the **Colors Only** option

   Image — asset pipeline pending  
   Smart column edit dialog showing Colors Only display option in Rich Filters for Jira Dashboards.
9. Click **Update**.
10. Refresh the dashboard. In the *Rich Filter Controller* gadget, select the option *Top Priority* in the smart filter *Warnings,* and click **Apply**. You'll notice that the *Rich Filter Results* gadget displays only the issues that satisfy the JQL condition of the *Top Priority*clause (`priority in (1,2) and status = Open`) and that in the *Delivery* view, next to the *Priority* field, a new column with the header *R* displays color tags for the at-risk issues (`priority in (1,2) and assignee is EMPTY`).

    Image — asset pipeline pending  
    Rich Filter gadgets with Top Priority selected in Warnings smart filter, displaying filtered results.

Smart filters are a very powerful mechanism that allows you to create complex filtering options, add computed columns to your views, and highlight issues using color tags.

## See also

[Configuring Smart Filters](/cms_trial/space/RFCDOC/783941713/Configure+smart+filters/)

[Add Rich Filter Statistics gadgets to your dashboard](/cms_trial/space/RFCDOC/783941968/Add+rich+filter+statistics+gadgets+to+your+dashboard/)