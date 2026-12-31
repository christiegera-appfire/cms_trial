# BigPicture integration

![TryItButton (2).png](/cms_trial/assets/08d8adf9-5fa9-4086-b2f9-ebd2db4afe54.png)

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

   ![app-configuration-7pace-integration.png](/cms_trial/assets/1ee33a1e-0bdf-400f-a7c3-291e6f711ef8.png)
3. Save the change.

## Gain insight into team member capacity

With BigPicture, you can define resource capacity based on workload plans, holidays, and individual absences. Now, with the 7pace Timetracker integration, you can view capacity information by team member.

### Access

The BigPicture capacity is displayed in many places across 7pace:

#### Times Explorer

From the 7pace [**Times Explorer**](/cms_trial/space/7TFJ/1920729127/Times+Explorer+view/), click the BigPicture and 7pace integration button, and filter for a time period to view capacity notes (**On Track**, **Below Capacity**, **Above Capacity**) for each team member.

![Get a birds-eye view of team member capacity.](/cms_trial/assets/61729a4d-bcd6-4a49-bfdd-2caacfecde8a.png)

Or, group the *Times Explorer* view by a custom field, such as **activity type,** to see where team members are spending their time.

![image-20250610-224345.png](/cms_trial/assets/23b48566-ee13-4f30-96ba-b2bdf1718467.png)

#### Approval periods

In [**Approval Periods**](/cms_trial/space/7TFJ/2651455520/Approval+periods/), capacity is displayed next to specific user in period This allows managers to determine if users are on track with their tasks. The warning icon appears when logged hours do not match capacity.

![capacity-approval-periods.png](/cms_trial/assets/88d91da5-9f7c-4053-b271-5d18bbad6c6d.png)

#### Monthly view

Total capacity for of a current user for a specific month is displayed in [**Monthly view**](/cms_trial/space/7TFJ/1202094136/Monthly+view/):

![capacity-monthly-view.png](/cms_trial/assets/f2226032-14bd-4d3c-9edc-5839a2d10dd7.png)

#### Weekly view

Total capacity for of a current user for a specific week is displayed in [**Weekly view**](/cms_trial/space/7TFJ/1201930328/Weekly+view/):

![weekly-view.png](/cms_trial/assets/e853cbea-9390-4b63-8968-df5a4715782c.png)

#### Timesheet view

Total capacity is displayed in [**Timesheet view**](/cms_trial/space/7TFJ/1828782116/Timesheet+view/).

![capacity-timesheet-view.png](/cms_trial/assets/54e85906-4f38-40d4-a33d-e9e5ac8e6853.png)

#### Add Time

In [**Add Time**](/cms_trial/space/7TFJ/1202159710/Add+worklogs/)a user can check the remaining time (capacity - logged time), which provides context for individual contributors to submit accurate hours.

![capacity-add-time.png](/cms_trial/assets/be851fda-9971-4eb6-beda-90089e168626.png)

## Weekly view

![weekly-bp-integration.png](/cms_trial/assets/de327962-5651-47ac-8afa-829e05ab9464.png)

In the weekly view, you can check the following information from BigPicture:

- **Work capacity** - you can check it in the window’s header
- **Day-offs** - these days are marked by labels in the lower part of the window (**Weekend** labels in the example screenshot above):

  - Weekends
  - Holidays
  - PTOs
- **Non-working hours** - crossed-out time slots that are day-offs and hours outside of the working hours.
- **Planned tasks** - tasks assigned to the current user, present in the BigPicture’s Gantt module in the given period.

You can choose to display/hide day-offs and non-working hours by clicking the **Integrations** button in the header of the window:

![integratrion-options.png](/cms_trial/assets/fade8fad-91e8-44f5-a065-9e76a31bc806.png)

## Monthly view

Planned tasks (tasks assigned to the current user, present in the BigPicture’s Gantt module in the given period) are available in the Planned tasks tab.

![7pace-planned-tasks-monthly-view.png](/cms_trial/assets/64d25e7a-807b-4790-bb0a-550af7b21b1a.png)

## Timesheet

![timesheet-bp-integration.png](/cms_trial/assets/5a8bd508-fb51-45ab-bed9-2412dd5e1aa5.png)

- **Work capacity** - you can check it in the window’s header
- **Day-offs** - these days are marked by labels in the lower part of the window (**Weekend** labels in the example screenshot above):

  - Weekends
  - Holidays
  - PTOs
- **Non-working hours** - crossed-out time slots that are day-offs and hours outside of the working hours.
- **Planned tasks** - tasks assigned to the current user, present in the BigPicture’s Gantt module in the given period.

  ![Timesheet-planned-tasks.png](/cms_trial/assets/d844513f-b188-46fb-bd85-67fea266f8cf.png)

## Use Cases

### Track time in 7pace

7pace Timetracker strives to provide users with a seamless, integrated tool for [tracking time](/cms_trial/space/7TFJ/1202159710/Add+worklogs/). There’s no context-switching with 7pace Timetracker; everything you need to track time exists in Jira. The steps below illustrate how a software engineer adds time to a Jira work item.

1. In the right-hand pane, click the option in 7pace Timetracker for **+ Add Time**.

   ![Click the Add Time button.](/cms_trial/assets/9c69986a-6d09-4b22-ab0a-b1799faa81c9.png)
2. Select the date, enter the duration, a comment (if necessary), and complete any custom fields, **Billable** and **Activity type** in this example.

   ![Complete the fields in the Add Time window.](/cms_trial/assets/da69014f-e121-48bb-b77d-39d73886d2d0.png)
3. **Save** the worklog.

After saving the worklog, view Timetracker insights, which display the original estimate and the actual time logged. You can also view the time tracked on the work item by user.

![Gain insight into estimates vs actuals in 7pace Timetracker.](/cms_trial/assets/3a4ab199-e0df-45ed-91b2-5f7ec9bb95a4.png)

### Custom fields: Track billable R&D time in BigPicture

In this example, we’ll display two custom time tracking fields in BigPicture, **Activity Type** and **Billable**, which allow us to learn more about how team members track time.

To begin, open a BigPicture project in the Gantt chart. Here, epics and work items display along with original time estimates and actual time spent. At the highest level, we see that we planned to spend about 19 1/2 weeks on the sample project, and so far, the team has worked about 12 1/2 weeks.

![Compare budgeted time to actual time in BigPicture.](/cms_trial/assets/aca7a603-a57f-4fda-92e9-17cbbd7fc4c4.png)

Now, let’s drill down to each epic and view time tracking data at a more granular level.

![Drill down to see how time is spent on each epic](/cms_trial/assets/d6e616a6-a1fa-4876-a871-89e9cbd37dca.png)

Next, let’s add custom time tracking information from 7pace to the BigPicture Gantt chart. First, we’ll add the custom field for **Activity type: R&D**.

![Add 7pace Timetracker fields to BigPicture](/cms_trial/assets/5c252f36-d5d3-4167-98c0-8898514bd82b.png)

Then, **Billable** hours.

![Include billable hours in the Gantt chart.](/cms_trial/assets/cda248e2-bde6-4f5c-8b2a-f2aaf4d418b6.png)

Now, we see additional information from 7pace Timetracker on the Gantt chart, illustrating how the team tracked billable research and development time in the project.

![Display columns in the Gantt chart from 7pace Timetracker.](/cms_trial/assets/6b88b40b-60ad-4490-af5e-817358025974.png)

If necessary, we can aggregate the R&D time on the Gantt chart and gain insight into how these activities influence the overall project.

![image-20250610-220445.png](/cms_trial/assets/132b880e-fe95-4854-9d69-33ae964a307f.png)