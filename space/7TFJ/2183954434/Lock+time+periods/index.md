# Lock time periods

An essential aspect of time tracking from a manager’s perspective is the ability to lock past periods for editing. This feature allows managers to prevent modifications, such as adding, changing, or deleting worklogs for specific historical time periods. This is critical for ensuring accurate and consistent time reporting. Once you finalize data, for example, by generating an invoice or exporting time entries to an HR system, restrict further changes to maintain reliable data.

You must be a Jira admin to configure and lock time periods. This setting affects all projects in your Jira instance.

## Watch the video

The following video introduces the lock time period feature.

Video transcript

An essential aspect of time tracking from a manager’s perspective is the ability to lock past periods for editing. This feature allows managers to prevent modifications such as adding, changing, or deleting worklogs for specific historical time periods. This is critical for ensuring accurate and consistent time reporting. Once data has been finalized, for example, by generating an invoice or exporting time entries to an HR system, further changes should be restricted to maintain reliable data. Locking past periods in 7pace timetracker for Jira is an action that is performed and managed by admins. Use the following steps to manage and lock time periods. Click settings, time periods, and create a schedule. First, define cadence. Here, there are three options: weekly, every two weeks, and monthly. Then select a start date. In this example, the start date is July 1st. After defining the first period, subsequent periods are automatically generated. Likewise, if the cadence is set to monthly and the start date is set to July 15th, the next new time period begins on August 15th. Note that for monthly cadences, the start date cannot be set  to the 29th, 30th, or 31st of the month since these dates don’t exist in every month. Save the schedule. Now, from the time periods link in the left-hand pane, the defined time period is visible. Note that past time periods will also be displayed and the most recent one will be at the top of the page. Click the lock time button. The lock time window displays and alerts you that the time will be locked for everyone. To proceed, click yes, lock time. Now the time periods page displays the period as locked. The date it was locked, and the admin who locked it at that time. And when you click the link to the times explorer, locked work logs can no longer be edited. This lock applies to all views, including monthly, weekly times explorer and item view. The split time periods feature is beneficial to teams that require weekly time period locking but operate on a monthly billing cycle. In this scenario, a weekly time period that begins on Monday, can be automatically split at the end of the month. For example, the weekly time period would begin on Monday, July 28th, but would be automatically split on the last day of the month, a Thursday. To summarize, the ability to define time periods and lock them ensures accuracy and consistency in time reporting

## Manage time periods

Use the following steps to define a time period:

1. In 7pace TimeTracker, go to **App Settings** > **Approval Periods** in the left sidebar.
2. A message displays alerting you that time periods have not been defined. Click **Go to App Settings**.

   Image — asset pipeline pending  
   The first time you click the Time Periods link, a message displays alerting you that time periods haven't been created. Click the Go to App Settings link.
3. The *Manage Time Periods* page displays. Click **Create schedule**.
4. Define a **Cadence**. There are three options:

   1. Weekly
   2. Every 2 weeks
   3. Monthly
5. Select a **Start date**. In the example below, the **Start date** is July 1. After defining the first period, subsequent periods are automatically created. In this example, the next monthly period would begin on August 1.

   Image — asset pipeline pending  
   A sample monthly time period that begins on July 1.
6. Click **Save schedule**.

A monthly cadence cannot begin on the 29th, 30th, or 31st of the month, since these dates don’t exist in every month of the year.

After saving, the *Manage Time Periods* page displays a summary of your new time period.

Image — asset pipeline pending  
After clicking save, a summary of the time period displays.

## Lock and unlock time periods

After defining a time period using the steps above, it can be locked and unlocked from the *Time Periods* page. Here, past time periods will also be displayed, and the most recent one will be at the top of the page.

Image — asset pipeline pending  
Click the Time Periods link in the left-hand pane to lock and unlock time periods.

### Lock time periods

Use the following steps to lock a time period:

1. In the *Time Periods* page, click **Lock time**. The *Lock time* dialog displays, confirming that time will be locked for everyone.

   Image — asset pipeline pending  
   The Lock time window that includes a note alerting you that time will be locked for everyone.
2. Click **Yes, lock time**.  
   The Time Periods page displays the period as locked, the date it was locked, and the admin who locked the time. Now, time is locked in every view, including *Monthly*, *Weekly*, *Timesheet*, the *Times Explorer*, and *Item View*. Worklogs can no longer be edited. To verify, navigate to any worklog in the locked period; the edit controls are disabled.

   Image — asset pipeline pending  
   A locked worklog - time cannot be edited.

### Unlock time periods

Use the following steps to unlock a time period:

1. From the *Time Periods* page, click **Unlock time**.  
   The Unlock Time window displays, alerting you that time will be unlocked for everyone.

   Image — asset pipeline pending  
   The Unlock time window where you can click Yes, unlock time.
2. Click **Yes, unlock time**.  
   Worklogs from the specified time period can now be edited.

   Image — asset pipeline pending  
   A worklog that can now be edited.

## Split time periods

The Split time periods feature is beneficial to teams who require weekly time period locking, but operate on a monthly billing cycle. In this scenario, a weekly time period that begins on Monday can be automatically split at the end of the month. For example, a weekly time period beginning on Monday, July 28th splits automatically on the last day of the month, which falls on a Thursday.

Image — asset pipeline pending  
A completed weekly time period that is automatically split on the last day of the month.

Image — asset pipeline pending  
A calendar showing that July 28th is a Monday and the last day of the month, July 31st, is a Thursday.