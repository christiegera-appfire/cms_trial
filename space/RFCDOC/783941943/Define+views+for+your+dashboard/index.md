# Define views for your dashboard

## Overview

By the end of this tutorial, you will know how to display several views of the issues list on the *Rich Filter Results* gadget. A view contains a list of fields to be displayed by the gadget.

Image — asset pipeline pending  
Rich Filter Results gadget displaying multiple field views for issues in Rich Filters for Jira Dashboards.

Views allow you to display large amounts of information logically organized and avoid horizontal scrolling as much as possible. You can also define different views for different situations (for example, in different contexts, you might want to focus on different fields).

For this tutorial, you need to have already created:

- A *rich filter*
- A dashboard with one *Rich Filter Controller* gadget and one *Rich Filter Results* gadget based on your *Rich Filter*.

We have used the dashboard created in [the previous tutorial](/cms_trial/space/RFCDOC/783941937/Build+a+simple+interactive+Jira+dashboard/).

### Add multiple views to your *Rich Filter Results* gadget

1. Open your *Rich filters* page as described in the [first tutorial](/cms_trial/space/RFCDOC/783941927/Create+and+access+rich+filters/).
2. Click the *Views* tab.

   Image — asset pipeline pending  
   Views tab in Rich Filters for Jira Dashboards Results gadget configuration.
3. You can create a new view called `Requester` by clicking the **Create view** button.

   Image — asset pipeline pending  
   Create View dialog for new 'Requester' view in Rich Filters for Jira Dashboards.
4. In the view you just created, add the columns Issue Type, Key, Priority, Summary, Reporter, and *Status*.

   Image — asset pipeline pending  
   Requester view in Rich Filters for Jira Dashboards showing Issue Type, Key, Priority, Summary, Reporter, Status columns.
5. Open the dashboard based on your rich filter or build a new one. The *Rich Filter Results* gadget displays the issues using the view (the list of columns) you configured in the previous step.

   Image — asset pipeline pending  
   Rich Filter Results gadget on a dashboard displaying issues in a list view with multiple columns.
6. Go back to the *Views* tab of your *Rich filters* page.

You can keep the dashboard open in the current tab and open the *Rich filters* page in another tab to easily switch between the two.

1. Create another view called `Delivery`with the columns: *Issue Type, Key, Priority, Summary, Assignee, Status, and Resolution*. Your rich filter now has two views: *Requester* and *Delivery*.

Image — asset pipeline pending  
Rich Filters for Jira Dashboards gadget showing two available views - Requester and Delivery.

1. Return to your dashboard and refresh it. The two views you have defined are now available in the *Rich Filter Results* gadget, which allows you to switch between views.

Image — asset pipeline pending  
Rich Filter Results gadget with a dropdown menu showing Requester and Delivery view options.

You can now reorder columns within each view, and reorder the views themselves. See [Configuring Views](/cms_trial/space/RFCDOC/783941729/Configure+views/) for details.

### See also

[Configuring Views](/cms_trial/space/RFCDOC/783941729/Configure+views/)

[The Rich Filter Results Gadget](/cms_trial/space/RFCDOC/783941759/The+Rich+Filter+Results+Gadget/)

[Use working queries in your dashboard](/cms_trial/space/RFCDOC/783941950/Use+working+queries+in+your+dashboard/)