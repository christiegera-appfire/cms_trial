# Add Time Dialog

7pace Timetracker's *Add Time* dialog features smart search and keyboard support and can be configured in three modes: Timeframe, Duration, or a combination of both.

The *Add Time* dialog box displays when you click **Add Time** or when you edit time on the Monthly, Timesheet, or Times Explorer pages. You can also add time directly from the work item form.

The *Add Time* dialog features a modern design consistent with Azure DevOps (ADO) user interface. It includes keyboard support and the ability to:

- Quickly select specific work log durations (0.5h, 1h, 2h, 4h)
- Mark tracked time as billable.

Image — asset pipeline pending  
Add Time dialog showing the work item search, date, time entry fields, and activity options.

The user name displayed at the top of the *Add Time* dialog defaults to the user who is signed in on the Monthly and Timesheet pages. On the Times Explorer page, depending on the role configured in **Settings** to add/edit time, a user may be able to click in this field and select another user to add or edit a time entry.

To display search results, begin typing a work item name or number. If you hold the pointer over a work item in the **Search work items** results, the work item hierarchy and project name display inside a tooltip.

Image — asset pipeline pending  
Search work items results in the Add Time dialog showing matching work items with a tooltip showing the hierarchy and project name.

If a 7pace Timetracker administrator enables **Prevent Time Entry Against Closed Items** in **Settings** > **Rules**, a `This work item is closed` message displays if you try to add time to a closed work item.

Beginning with 7pace Timetracker version 5.42.0, additional search filters allow you to filter items based on attributes.

Beginning with 7pace Timetracker version 5.44.0, administrators can [set global/default filters for the whole organization](/cms_trial/space/7TFA/1253540033/General+Settings/).

Additional filter options can be displayed by entering a forward slash in the work item search field.

Image — asset pipeline pending  
Filter menu in the Add Time dialog showing the available search filter options.

Once you select a filter, choose a value.

Image — asset pipeline pending  
Filter by Status selected in the Add Time dialog with Active and Approved options shown.

Image — asset pipeline pending  
Filter by Status selected in the Add Time dialog with Project, Status, and Type options shown.

The applied counter filter increments based on the number of filters applied.

Image — asset pipeline pending  
Filter counter indicating the number of active search filters in the Add Time dialog.

Click the counter to see a list of applied filters, and click the **X** to remove a filter.

Image — asset pipeline pending  
List of active search filters with options to remove individual filters.

Filters are applied when searching by keywords, and filters are ignored when searching by ID number.

After selecting an open work item, the calendar opens and defaults to today’s date. Depending on how your system is configured, you may or may not be able to select a time beyond the present date.

Image — asset pipeline pending  
Add Time dialog showing the date selection field for a work item.

Also, depending on how your system is configured, you may or may not be able to switch between **Timeframe** and **Duration** mode.

With **Timeframe** enabled, the *Add Time* dialog displays as shown in the following image.

When you change the **From**, **To**, or **Duration** fields, the corresponding fields also update and reflect the text input in the first field.

Image — asset pipeline pending  
Add Time dialog in Timeframe mode with From, To, and Duration fields.

With **Duration** mode enabled, the *Add Time* dialog appears similar to the following image:

Image — asset pipeline pending  
Add Time dialog showing the duration field.

With **Allow Both Modes** enabled, a toggle button displays, allowing you to toggle back and forth between the duration and timeframe methods.

Image — asset pipeline pending  
Add Time dialog with the toggle for switching between Timeframe and Duration modes.

After completing the timeframe section, select a corresponding **Activity Type** and add a multi-line comment. Depending on your system settings in **Settings**>**Rules**, the **Work Item**, **Activity Type**, and **Comment** fields may or may not be required.

Image — asset pipeline pending  
Add Time dialog showing the required Work Item, Activity Type, and Comment fields.

Image — asset pipeline pending  
Add time dialog showing Comments field left blank.

If a required field is blank, a notification displays next to each field that must be completed.

Image — asset pipeline pending  
Validation messages displayed for required fields that have not been completed.

After completing all required fields, click **Save**.