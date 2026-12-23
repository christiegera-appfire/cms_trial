# SLA panel

The SLA panel displays SLA progress and asset commitment results directly in Jira work items. You can use it to track remaining time, view SLA deadlines, identify breaches, and monitor asset availability, downtime, and reliability.

Each applicable SLA or asset commitment appears as a separate card in the panel.

The panel uses colors, icons, and status indicators to help you interpret results. You can also customize which information appears and how SLAs are ordered.

Image — asset pipeline pending  
An SLA panel created by Time to SLA for Jira Cloud on the Jira work item view.

The panel uses colors, icons, and a progress bar to show SLA status. You can also customize which information appears and how SLAs are ordered.

## Who can view the SLA panel

By default, anyone with access to a Jira work item can view its SLA panel, provided an SLA applies to that work item and the panel is visible.

Administrators can restrict SLA panel access to specific users or groups through Time to SLA's permission settings.

Access to detailed SLA configuration information is controlled separately.

## Open the SLA panel

In the Forge-based version of Time to SLA for Jira Cloud, the SLA panel doesn't always appear automatically in work item views.

You can open it for an individual work item, or a Jira administrator can configure it to appear automatically for everyone.

### Open the SLA panel for a work item

1. Open a Jira work item.
2. Select the **Time to SLA** icon in the top menu.

   Image — asset pipeline pending  
   A screenshot showing where the Time to SLA icon is in the top menu.

   - If you don't see it, open the Jira **More (⋯)** menu and look for **Time to SLA**.

The SLA panel appears in the work item view.

This opens the panel for the current work item only. Repeat these steps to open it on other work items.

### Make the SLA panel visible for everyone

If you're a Jira administrator, you can configure the SLA panel to appear automatically on work items.

1. Open any Jira work item.
2. Select the **Time to SLA** icon in the top menu.

   - If you don't see it, open the Jira **More (⋯)** menu and select **Time to SLA**.
3. When the SLA panel appears, select **More (⋯)** next to the panel.

   Image — asset pipeline pending  
   image-20251118-142501.png
4. Select **Show for all work items**.

The SLA panel now appears automatically for users on work items in the project.

For additional context about this change, see [Changes after the Forge migration](/cms_trial/space/TTSC/2513797296/Changes+after+the+Forge+migration/).

## Understand the SLA panel

Each SLA card provides information about an SLA's progress, status, and target.

The information displayed depends on your SLA configuration and the panel's display settings.

The following elements can appear on an SLA card.

Image — asset pipeline pending  
Three SLA panels in different statuses - In progress, met, and breached.

1. The name of the SLA being tracked.
2. Click to view detailed information about this SLA. Only users with access to the SLA configuration page can view this data.
3. Hold the pointer over these icons to see details like SLA goal and calendar name.
4. ⏳ SLA Start Date > ⌛ SLA Target Date.
5. The SLA status in **blue** means your SLA is progressing.
6. **Elapsed:** The time that has passed since the SLA started.

   - **Remaining:** The time left to meet the SLA goal.
7. SLA End Date.
8. The SLA status in **green**means your SLA has been successfully met.
9. The SLA status in **red**means your SLA is overdue/breached/violated.
10. If you miss your SLA deadline, this will show you the overdue duration.
11. The progress bar shows how far your SLA has progressed. It will continue to count after your SLA is overdue.

If you’d like to display the target date on a custom field, [learn how](/cms_trial/space/TTSC/35684678/SLA+custom+field/) here.

## Colors and icons

The SLA panel dynamically changes as the SLA progresses. Here’s what the different colors and icons indicate:

| **Color/Icon** | **What it means** |
| --- | --- |
| Image — asset pipeline pending SLA panel status (blue) that shows 'SLA in progress'. | The SLA is in progress and on tract. |
| Image — asset pipeline pending SLA panel status (orange) that shows 'SLA is in critical zone'. | The SLA is in progress but in the **critical zone**, which means the deadline is approaching. You can change when the SLA will be in the critical zone in the [SLA configuration](/cms_trial/space/TTSC/35651691/Define+SLAs/). |
| Image — asset pipeline pending SLA panel status (green) that shows 'SLA has been met'. | The SLA goal has been met successfully. |
| Image — asset pipeline pending SLA panel status (red) that shows 'SLA is breached'. | The SLA is exceeded/breached/violated. |
| Image — asset pipeline pending SLA panel status (grey) that shows 'no target'. | The SLA doesn’t have a target. There can be three reasons:   1. `No target` is chosen as the goal. 2. `Negotiation date` is chosen as the goal, but it hasn't been set on the work item yet. 3. The JQL works, but the start condition hasn't been met yet. The SLA will start counting when the condition is met. |
| Image — asset pipeline pending SLA panel status (blue with moon icon) that shows 'out of working hours'. | The SLA’s calendar is out of working hours. |

## Asset commitments

If you use the Assets integration, the SLA panel can also display asset availability, downtime, and reliability commitments for the asset associated with a work item.

An asset commitment card displays:

- The associated asset.
- The measured value and commitment target.
- The measurement period.
- The compliance status: **Compliant**, **At risk**, **Not compliant**, or **Collecting data**.

To review the asset's downtime history and additional performance metrics, open the three-dot menu on the commitment card and select **Show history**.

For more information, see **Understand asset commitment results**.

## How to customize the SLA panel

On the **Administration** > **SLA Panel** page, you can customize your SLA panel, such as where the panel appears and what’s shown on it. The settings include the following:

Image — asset pipeline pending  
Different configuration options available on the Time to SLA for Jira Cloud SLA Panel screen.

1. **Display Options –** The SLA Panel can be displayed on the right, the left, or both.

   - **Display “Where is my SLA” helper panel on issues missing an SLA –** This is enabled by default, but you can remove the helper panel if you’d rather not have it displayed.
2. **Shown in SLA panel –** Select which parts you want to display on the SLA panel.
3. **Duration Format –** Choose which units should be included in the duration format.
4. **SLA Context –** The SLA panel will display SLAs based on this selection.
5. **Completed SLAs** – Check this box to hide completed SLAs from the SLA panel.
6. **Out of working hours** **–** Check this box to hide SLAs from the SLA panel when their calendar is set to out of working hours
7. **Paused SLAs –** Check this box to hide paused SLAs from the SLA panel.
8. **Not started SLAs –** Check this box to hide not started SLAs from the SLA panel. New instances have this setting disabled by default.
9. **SLA Order –** You can order your SLA panels based on Urgency and Start Date. Or you can create a custom sorting option.

**SLA Order – Urgency:** SLAs will be ordered by their states (Running, Paused, Stopped) and then by remaining time.

If there are multiple SLAs in each SLA state, they will be placed in the following order:

1. Longest breach
2. Shortest breach
3. Shortest remaining time
4. Longest remaining time

**SLA Order – Start Date:** SLAs will be ordered based on their start date. It can be Ascending or Descending.

**SLA Order – Custom:** Order your SLAs as you wish. The world is your oyster.

1. **Live Preview –** As you select your options, watch the right-hand side to see a live preview of what the SLA panel will look like.