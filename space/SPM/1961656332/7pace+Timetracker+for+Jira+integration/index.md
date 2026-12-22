# 7pace Timetracker for Jira integration

## Integration overview

[7pace Timetracker for Jira](https://appfire.atlassian.net/wiki/spaces/7TFJ) is a streamlined, intuitive time-tracking app for recording, managing, and reporting time. Designed to support managers and individual contributors, it simplifies time-tracking tasks across the board. In BigPicture, you can define resource capacity based on workload plans and non-working days resulting from holiday plans and individual absences.

### Track time by custom fields or individuals

Add 7pace Timetracker columns to the Gantt and Scope column views. You can add the following fields:

- Custom fields from 7pace
- People

And then view the time spent on projects, categorized by either option.

Each column will display the time logged with a selected custom field value, for example, billable hours or time logged by a specific person. If two people worked on a task, you can add a column for each person to see how the logged time was distributed among them.

Image — asset pipeline pending  
image-20250415-065936.png

Once you click **7pace Timetracker columns**, you’ll see the window with the following elements:

- **List of added 7pace columns** - you can add one column multiple times, enabling different aggregations. To remove a column, click the **X** icon next to it.
- **Filter by custom fields** - use it to narrow down the list of available columns on the left.
- **List of columns available for selection** - the selected columns have a counter displaying how many times a column is added.
- **Seach box** - start typing to find a column by name.
- **Recently used** - click to see the recently used columns.

Image — asset pipeline pending  
image-20250416-085003.png

### Compare the time spent vs. person capacity

Compare the time spent vs. person capacity on the [7pace Timetracker’s Times Explorer](https://appfire.atlassian.net/wiki/spaces/7TFJ/pages/1924595956) and quickly understand if team members are below, at, or over capacity.

#### Access

The capacity badges are visible to users with BigPicture’s **Resource Administrator** or **App admin** role.

Image — asset pipeline pending  
With BigPicture integration active, you can view individual capacity in the Times Explorer.

### Full integration

To get the most across both apps, enable the integration in 7pace Timetracker and BigPicture.

The process is described in detail in the *Step-by-step integration process* section below.

### Partial integration

When integration is enabled only in BigPicture and disabled in 7pace Timetracker, data flows one way, from 7pace Timetracker to BigPicture. You won’t be able to use BigPicture data in 7pace Timetracker.

Conversely, if integration is enabled in 7pace Timetracker but disabled in BigPicture, you can use BigPicture data in 7pace Timetracker, but you won’t be able to add 7pace Timetracker columns to the Gantt and Scope modules in BigPicture.

## Integration functionality

In *Times Explorer*, the icons at the top of the page indicate that 7pace Timetracker displays individual capacity from BigPicture.

You can quickly view cumulative time tracking data along with an individual’s capacity:

- on track (logged time in 7pace = capacity in BigPicture)
- above capacity (logged time in 7pace > capacity in BigPicture)
- below capacity (logged time in 7 pace < capacity in BigPicture)

Image — asset pipeline pending  
View individual capacity in the Times Explorer.

### Person capacity view

#### Private views

Once the integration is enabled, a new **Person capacity** view will be available in *Times Explorer*.

Image — asset pipeline pending  
image-20250424-075851.png

This view can’t be removed. However, the view can be modified and saved as a new layout.

Image — asset pipeline pending  
image-20250424-080309.png

#### Group by

Use the **Group by** feature to group data by person.

Image — asset pipeline pending  
image-20250424-080520.png

## Step-by-step integration process

### I don’t have 7pace Timetracker for Jira installed

If you don’t have 7pace Timetracker for Jira installed, start with the instructions below from the beginning.

### I have 7pace Timetracker for Jira installed

If you already have 7pace Timetracker for Jira installed, skip to step 8 below.

1. Go to **BigPicture App Configuration** > **Integrations**  > **7pace Timetracker**.

   Image — asset pipeline pending  
   image-20250414-131326.png
2. Click **Try 7pace for free**. You’ll be redirected to the Atlassian Marketplace page.

   Image — asset pipeline pending  
   image-20250414-131540.png
3. Click **Try it free** in the top-right corner.
4. Select a site where 7pace Timetracker for Jira will be installed.

   Image — asset pipeline pending  
   image-20250414-131843.png
5. To confirm, click **Start free trial**. You’ll be moved to your Jira apps.
6. Confirm again by clicking **Start free trial**.

   Image — asset pipeline pending  
   image-20250414-132115.png
7. Once the app is added to your Jira, you’ll see the following message in the bottom-left corner.

   Image — asset pipeline pending  
   image-20250414-132332.png
8. When you open 7pace Timetracker, you’ll see the message that BigPicture is ready to integrate.

   Image — asset pipeline pending  
   image-20250414-132614.png
9. Click **Go to Integrations**.
10. To enable the BigPicture integration, click **Enable integration**.

    Image — asset pipeline pending  
    image-20250414-132914.png
11. If you want to view Time Spent in the Gantt, Scope, and Board modules, enable the integration on the BigPicture side as well.
12. Go to **BigPicture App Configuration** > **Integrations**  > **7pace Timetracker**.
13. Turn on the **Enable 7pace Timetracker integration** toggle switch and click **Save**.

By enabling this integration, you acknowledge and confirm that your 7pace Timetracker data will be stored in the EU.

Image — asset pipeline pending  
image-20250414-133947.png

1. That’s all! The integration is now bi-directional.

## Disable integration

To disable the integration in 7pace Timetracker:

1. Go to **7pace Timetracker Settings** > **Integrations**.
2. Find BigPicture.
3. Click **Disable integration**.

   Image — asset pipeline pending  
   image-20250414-082125.png

To disable the integration in BigPicture:

1. Go to **BigPicture App Configuration** > **Integrations**  > **7pace Timetracker**.
2. Turn off the **Enable 7pace Timetracker integration** toggle switch and click **Save**.

   Image — asset pipeline pending  
   image-20250415-070732.png