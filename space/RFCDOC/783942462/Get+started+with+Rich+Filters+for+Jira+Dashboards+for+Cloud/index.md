# Get started with Rich Filters for Jira Dashboards for Cloud

This article gives newcomers to the [Rich Filters for Jira Dashboards](https://marketplace.atlassian.com/apps/1214789/rich-filters-for-jira-dashboards?hosting=cloud&tab=overview) app a quick introduction, explaining what it is and can do, how to access it, and how to use it to create a simple dashboard.

## Before you start

Make sure that you have:

- Access to a Jira instance with the [Rich Filters for Jira Dashboards](https://marketplace.atlassian.com/apps/1214789/rich-filters-for-jira-dashboards?hosting=cloud&tab=overview) app installed.
- One or more existing [Jira filters](https://support.atlassian.com/jira-software-cloud/docs/save-your-search-as-a-filter/) will be a base for your rich filters
- A basic understanding of [Jira Query Language (JQL)](https://www.atlassian.com/software/jira/guides/expand-jira/jql)

## Why should I use Rich Filters for Jira Dashboards?

**Rich Filters for Jira Dashboards** lets you take control of your Jira. It provides a powerful and flexible toolset for generating custom data views and reports, delivered in a user-friendly, intuitive package. You can replace multiple Jira dashboards with a single, rich, filter-powered dashboard, keeping all your functionality in one place and improving productivity.

## The final result of this tutorial

When you've worked through all the steps in this tutorial, you should have a dashboard that includes:

- A Rich Filter Controller gadget includes two filter buttons to filter the issues in your dashboard.
- A Rich Filter Results gadget to display the list of issues.

## 1. Create rich filters

A rich filter is a smart layer on top of a regular Jira filter that gives you extra options for filtering and displaying issues.

1. From the Jira menu, select **Apps > Rich Filters**.

   Image — asset pipeline pending  
   Rich Filters under Apps
2. On the Rich Filter Home screen, click **Create rich filter**.

   Image — asset pipeline pending  
   Rich Filter Home screen with Create rich filter button.
3. Enter a name, and choose an existing Jira filter to base it on (you need view access, not ownership).
4. Click **Create**.

Image — asset pipeline pending  
Details tab

## 2. Create a simple dashboard

1. From the Jira menu, select **Dashboards**and click**Create dashboard**.

   Image — asset pipeline pending  
   Jira Dashboards menu with Create dashboard option.
2. In the **Create dashboard** dialog box, enter a **Name** for your dashboard and save it.

   Image — asset pipeline pending  
   Create dashboard dialog with Name field for entering a dashboard name.
3. In the **Add a Gadget** panel, search for **Rich Filter Results**, add it, select your rich filter from its dropdown, and click **Submit**.

   Image — asset pipeline pending  
   Add a Gadget panel with Rich Filter Results gadget selected and configured.
4. Add a **Rich Filter Controller** gadget the same way. Search for it, add it, select the same rich filter, and click **Submit**.
5. Click **Done** to exit the edit mode.

Image — asset pipeline pending  
example of a dashboard in edit mode with two gadgets inserted

## 3. Add some static filters to your controller

1. Go back to your rich filter **Details** screen.
2. Select the **Static Filters** tab.
3. Click **Create static filter**.

   Image — asset pipeline pending  
   Static filters tab
4. In the *Create a static filter* dialog box, fill in the details:

   - **Name:**  `Closed`
   - **JQL**: `status = Closed`
5. Click **Create**
6. Create another static filter in the same manner with:

   - **Name:**  `Assigned to me`
   - **JQL**: `assignee = currentUser()`
7. Go back to your dashboard.
8. Refresh your dashboard with the **Optimized refresh** (▢)button.

   Image — asset pipeline pending  
   Optimized refresh button to reload the Rich Filters for Jira Dashboards dashboard.

You'll now see the static filters you created available as buttons in the **Rich Filter Controller** gadget. Try toggling them on and off and see how the issue list updates in real-time.

Image — asset pipeline pending  
Closed static filter

## Next steps

You can work through the [Tutorials](/cms_trial/space/RFCDOC/783941917/Tutorials/) articles in order, but each one works as a standalone topic, so you can jump to specific topics of interest if that suits you better.

You can use the rich filter you created in this article as a starting point for other tutorials.