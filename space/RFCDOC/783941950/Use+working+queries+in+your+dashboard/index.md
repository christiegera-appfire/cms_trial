# Use working queries in your dashboard

## Overview

By the end of this tutorial, you can split your list of issues into two groups: canceled and non-canceled. Each group will be displayed by its own *Rich Filter Results* gadget, which will be controlled by the same *Rich Filter Controller* gadget.

In this example, we consider *canceling* all the issues that have a non-empty resolution different from *Fixed* and *Done*. Depending on your Jira configuration, you might have different resolutions and conventions.

Image — asset pipeline pending  
Example query in Rich Filters for Jira Dashboards filtering issues by resolution status.

For this tutorial, you need to have already created:

- A *Rich Filter*
- A dashboard with one *Rich Filter Controller* gadget and one *Rich Filter Results* gadget based on your *Rich Filter*.

We have used the dashboard we worked with in [the previous tutorial](/cms_trial/space/RFCDOC/783941943/Define+views+for+your+dashboard/).

### Use Working queries

1. At the bottom of the *Rich Filter Results* gadget, click  **Menu** (▢) > **Configure gadget** for the *Rich Filter Results* gadget you already have in your dashboard.

   Image — asset pipeline pending  
   Rich Filter Results gadget menu with Configure gadget option to access working query settings.
2. Add the JQL resolution in the Working query field in (EMPTY, Fixed, and Done). This JQL filtering condition will always be combined (`AND`ed) with the JQL filter that feeds the gadget. Therefore, this gadget displays only issues with no resolution or the resolution *Fixed* or *Done* (which we consider *not-canceled* in this example). Click **Submit**.

   Image — asset pipeline pending  
   Rich Filter Results configuration dialog with Working query field set to filter by resolution values.
3. Rename the *Rich Filter Results* gadget as *Not Canceled* so that users understand what the gadget displays.

   Image — asset pipeline pending  
   Rich Filter Results gadget rename dialog in Rich Filters for Jira Dashboards set to 'Not Cancelled'.
4. The gadget's title is Not Canceled, and it only displays issues with resolution, either EMPTY (Unresolved), FixedorDone.  
   If you now click the *Closed* static filter in the *Rich Filter Controller*, the *Rich Filter Results* gadget will be updated to show only *fixed*/*done* issues. 

   Image — asset pipeline pending  
   Rich Filter Results gadget titled 'Not Cancelled' displaying issues filtered by resolution in Jira.
5. Add a new *Rich Filter Results* gadget to your dashboard. Configure it based on the same *rich filter* as the two other gadgets and add the *working query* `resolution that is not in (EMPTY, Fixed, Done)`.

   Image — asset pipeline pending  
   Rich Filter Results gadget configuration with working query filtering resolution in Rich Filters.
6. Select *Customize shown views,* and add only the *Delivery* view; the gadget displays only this view for the *canceled* issues. Submit the configuration of your gadget.   
     

   [Unmapped macro: inline-media-image — no content to fall back on]
7. Rename the gadget as *Canceled*.

   Image — asset pipeline pending  
   Gadget rename dialog in Rich Filters for Jira Dashboards being set to 'Cancelled'.

   The gadget's title is *Canceled* and only displays *canceled* issues using the *Delivery* view.
8. Optionally, select a different color for this gadget.

   Image — asset pipeline pending  
   Dashboard gadget color picker showing available color options.
9. Click the *Controller's* **Assigned to Me**static filterto turn it on. This will impact both *Rich Filter Results* gadgets (that is, all gadgets based on the same rich filter in the dashboard). The first shows the fixed/done issues assigned to the current user, and the second shows the canceled issues assigned to the current user.

   Image — asset pipeline pending  
   Rich Filters for Jira Dashboards Controller gadget with Assigned to Me filter activated.

The *working query* is a powerful and versatile mechanism for customizing your gadgets. For instance, it allows you to split your issues in different groups (overlapping or not), to be used by different gadgets. Except for the controller, all the rich filter gadgets provide this feature.

Also, if you use the `ORDER BY` clause in a working query, this will take precedence over the `ORDER BY` clause of the base filter, allowing you to customize the default sorting of issues for that gadget.

### See also

[Add dynamic filtering to your dashboard](/cms_trial/space/RFCDOC/783941954/Add+dynamic+filtering+to+your+dashboard/).