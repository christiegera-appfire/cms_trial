# BigPicture integration

Image — asset pipeline pending  
TryItButton (2).png

With the 7pace Timetracker and BigPicture integration, you can leverage time tracking information and:

- View tracked time in BigPicture using custom 7pace Timetracker fields.
- Gain insight into team member capacity, holidays, and days off.
- Check planned tasks.

## Watch a video

The following video takes you through the process of:

- Activating the 7pace Timetracker and BigPicture integration.
- Adding custom fields, Billable, and the R&D Activity type, to BigPicture’s Gantt chart.
- Tracking time in 7pace.
- Gaining insights into team member capacity.

## Turn on the integration

Use the following steps to activate the 7pace integration in BigPicture:

1. go to **App Settings > App Configuration > Integrations**.
2. Select the **7pace Timetracker** tab and use the slider to **Enable 7pace Timetracker integration**.

   Image — asset pipeline pending  
   app-configuration-7pace-integration.png
3. Save the change.

## Gain insight into team member capacity

With BigPicture, you can define resource capacity based on workload plans, holidays, and individual absences. Now, with the 7pace Timetracker integration, you can view capacity information by team member.

### Access

The BigPicture capacity is displayed in many places across 7pace:

#### Times Explorer

From the 7pace [**Times Explorer**](/cms_trial/space/7TFJ/1920729127/Times+Explorer+view/), click the BigPicture and 7pace integration button, and filter for a time period to view capacity notes (**On Track**, **Below Capacity**, **Above Capacity**) for each team member.

Image — asset pipeline pending  
Get a birds-eye view of team member capacity.

Or, group the *Times Explorer* view by a custom field, such as **activity type,** to see where team members are spending their time.

Image — asset pipeline pending  
image-20250610-224345.png

#### Approval periods

In [**Approval Periods**](/cms_trial/space/7TFJ/2651455520/Approval+periods/), capacity is displayed next to specific user in period This allows managers to determine if users are on track with their tasks. The warning icon appears when logged hours do not match capacity.

Image — asset pipeline pending  
capacity-approval-periods.png

#### Monthly view

Total capacity for of a current user for a specific month is displayed in [**Monthly view**](/cms_trial/space/7TFJ/1202094136/Monthly+view/):

Image — asset pipeline pending  
capacity-monthly-view.png

#### Weekly view

Total capacity for of a current user for a specific week is displayed in [**Weekly view**](/cms_trial/space/7TFJ/1201930328/Weekly+view/):

Image — asset pipeline pending  
weekly-view.png

#### Timesheet view

Total capacity is displayed in [**Timesheet view**](/cms_trial/space/7TFJ/1828782116/Timesheet+view/).

Image — asset pipeline pending  
capacity-timesheet-view.png

#### Add Time

In [**Add Time**](/cms_trial/space/7TFJ/1202159710/Add+worklogs/)a user can check the remaining time (capacity - logged time), which provides context for individual contributors to submit accurate hours.

Image — asset pipeline pending  
capacity-add-time.png

## Weekly view

Image — asset pipeline pending  
weekly-bp-integration.png

In the weekly view, you can check the following information from BigPicture:

- **Work capacity** - you can check it in the window’s header
- **Day-offs** - these days are marked by labels in the lower part of the window (**Weekend** labels in the example screenshot above):

  - Weekends
  - Holidays
  - PTOs
- **Non-working hours** - crossed-out time slots that are day-offs and hours outside of the working hours.
- **Planned tasks** - tasks assigned to the current user, present in the BigPicture’s Gantt module in the given period.

You can choose to display/hide day-offs and non-working hours by clicking the **Integrations** button in the header of the window:

Image — asset pipeline pending  
integratrion-options.png

## Monthly view

Planned tasks (tasks assigned to the current user, present in the BigPicture’s Gantt module in the given period) are available in the Planned tasks tab.

Image — asset pipeline pending  
7pace-planned-tasks-monthly-view.png

## Timesheet

Image — asset pipeline pending  
timesheet-bp-integration.png

- **Work capacity** - you can check it in the window’s header
- **Day-offs** - these days are marked by labels in the lower part of the window (**Weekend** labels in the example screenshot above):

  - Weekends
  - Holidays
  - PTOs
- **Non-working hours** - crossed-out time slots that are day-offs and hours outside of the working hours.
- **Planned tasks** - tasks assigned to the current user, present in the BigPicture’s Gantt module in the given period.

  Image — asset pipeline pending  
  Timesheet-planned-tasks.png

## Use Cases

### Track time in 7pace

7pace Timetracker strives to provide users with a seamless, integrated tool for [tracking time](/cms_trial/space/7TFJ/1202159710/Add+worklogs/). There’s no context-switching with 7pace Timetracker; everything you need to track time exists in Jira. The steps below illustrate how a software engineer adds time to a Jira work item.

1. In the right-hand pane, click the option in 7pace Timetracker for **+ Add Time**.

   Image — asset pipeline pending  
   Click the Add Time button.
2. Select the date, enter the duration, a comment (if necessary), and complete any custom fields, **Billable** and **Activity type** in this example.

   Image — asset pipeline pending  
   Complete the fields in the Add Time window.
3. **Save** the worklog.

After saving the worklog, view Timetracker insights, which display the original estimate and the actual time logged. You can also view the time tracked on the work item by user.

Image — asset pipeline pending  
Gain insight into estimates vs actuals in 7pace Timetracker.

### Custom fields: Track billable R&D time in BigPicture

In this example, we’ll display two custom time tracking fields in BigPicture, **Activity Type** and **Billable**, which allow us to learn more about how team members track time.

To begin, open a BigPicture project in the Gantt chart. Here, epics and work items display along with original time estimates and actual time spent. At the highest level, we see that we planned to spend about 19 1/2 weeks on the sample project, and so far, the team has worked about 12 1/2 weeks.

Image — asset pipeline pending  
Compare budgeted time to actual time in BigPicture.

Now, let’s drill down to each epic and view time tracking data at a more granular level.

Image — asset pipeline pending  
Drill down to see how time is spent on each epic

Next, let’s add custom time tracking information from 7pace to the BigPicture Gantt chart. First, we’ll add the custom field for **Activity type: R&D**.

Image — asset pipeline pending  
Add 7pace Timetracker fields to BigPicture

Then, **Billable** hours.

Image — asset pipeline pending  
Include billable hours in the Gantt chart.

Now, we see additional information from 7pace Timetracker on the Gantt chart, illustrating how the team tracked billable research and development time in the project.

Image — asset pipeline pending  
Display columns in the Gantt chart from 7pace Timetracker.

If necessary, we can aggregate the R&D time on the Gantt chart and gain insight into how these activities influence the overall project.

Image — asset pipeline pending  
image-20250610-220445.png