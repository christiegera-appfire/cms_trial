# Customize regional settings

Image — asset pipeline pending  
TryItButton (2).png

7pace Timetracker is integrated with your Jira instance, so regional settings are inherited from Jira.

## Select the first day of the week

The first day of the week in 7pace Timetracker can be either Monday or Sunday, depending on the respective Jira settings. To change the first day of the week in 7pace, please update the corresponding settings in Jira.

### How to set the first day of the week in Jira?

Please follow the [official Jira instructions](https://support.atlassian.com/jira/kb/how-to-set-monday-as-first-day-of-week-in-date-picker-calendar/) (marked for Data Center, but applicable to Cloud as well).

Go to the System settings:

Image — asset pipeline pending  
image-20251016-161613.png

Navigate to the ‘Look and feel’ section and select the desired value in ‘Use ISO8601 standard in Date Picker’.

| **Value** | **First day of week** |
| --- | --- |
| Yes | Monday |
| No | Sunday |

Image — asset pipeline pending  
image-20251016-161752.png

### How is it reflected in 7pace?

After you change the setting in Jira, it is automatically reflected in 7pace. If you don’t see the first day of the week changed, please refresh the page.

The first day of the week is reflected in various views – Monthly, Weekly, Timesheet.

For example, with the ISO8601 setting set to ‘No’ in Jira, 7pace will display Sunday as the first day of the week.

Image — asset pipeline pending  
image-20251016-162207.png

The first day of the week is also reflected in the date pickers in 7pace, too. The example below shows the ‘Add time’ dialogue date picker when the Jira ISO8601 value is set to ‘Yes’ – Monday is used as the first day of the week in 7pace.

Image — asset pipeline pending  
image-20251016-162611.png