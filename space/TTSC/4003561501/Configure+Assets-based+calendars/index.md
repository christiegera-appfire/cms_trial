# Configure Assets-based calendars

Use Assets-based calendars to dynamically determine which SLA calendar applies to a work item based on its associated asset.

This is particularly useful when you manage assets across multiple locations or teams with different working hours, time zones, and holidays. Instead of maintaining separate SLA configurations for each location, you can associate your assets with the appropriate Time to SLA calendars.

## How Assets-based calendars work

To use a calendar from Assets, establish a relationship between three components:

![image-20261209-141257.png](/cms_trial/assets/fc3559df-cc1f-4663-84f6-a59ef6176948.png)

- **Asset object** – The asset associated with a Jira work item, such as a server or data center.
- **Referenced Assets object** – An object that identifies which calendar applies to the asset.
- **Time to SLA calendar** – The calendar that defines the working hours, time zone, holidays, and exceptions used to calculate the SLA.

When an asset is selected on a work item, Time to SLA follows the asset's calendar reference and applies the linked Time to SLA calendar.

Calendar settings are not synchronized from Assets. You still manage working hours, time zones, holidays, and exceptions in Time to SLA.

## Before you begin

Ensure that:

- You meet the prerequisites described in [**Configure Assets-based SLA goals**](/cms_trial/space/TTSC/4002709817/Configure+Assets-based+SLA+goals/).
- You have created or identified the Assets objects you want to associate with calendars.
- You have configured the required calendars in Time to SLA.

For more information about creating calendars, see [**Calendars**](https://appfire.atlassian.net/wiki/spaces/TTSC/pages/35750012/Create+calendars?atl_f=PAGETREE).

## Step 1: Prepare calendar objects in Assets

In this example, we'll create a dedicated object type to represent regional support calendars. If you already have suitable objects in your Assets schema, you can reuse them.

1. In Jira, go to **Assets** > **Schemas**.
2. Open the schema containing your assets.
3. Create an object type named `Support calendars`.
4. Create an object for each calendar you want to use, such as:

   - Germany
   - US East
   - Singapore

These objects act as references to your Time to SLA calendars. You do not need to configure working hours or holidays on these objects.

## Step 2: Associate your assets with calendar objects

Create an attribute on your asset object type that references the appropriate calendar object.

1. In your Assets schema, select the object type containing the assets you want to track.
2. Open the **Attributes** tab.
3. Add an attribute with the following configuration:

| **Setting** | **Example value** |
| --- | --- |
| Name | SupportCalendar |
| Type | Object |
| Type Value | Support calendars |

1. Click **Add**.
2. Open the **Objects** tab and select an asset.
3. In the **SupportCalendar** attribute, select the corresponding calendar object.
4. Repeat this for the other assets you want to use with Assets-based calendars.

For example, associate the Frankfurt data center with the Germany object.

## Step 3: Link Assets objects to Time to SLA calendars

After establishing the object references in Assets, link each calendar object to its corresponding calendar in Time to SLA.

1. In Time to SLA, go to **Calendars**.
2. Create a new calendar or edit an existing one.
3. In the **Assets object** field, select the corresponding Assets object.

   For example, select the Germany object for the Germany Calendar.
4. Configure or review the calendar's time zone, working hours, holidays, and exceptions.
5. Click **Save**.
6. Repeat these steps for each calendar you want to use.

On the **Calendars** page, the **Assets object** column displays the object linked to each calendar.

## Step 4: Configure your SLA goal

1. In Time to SLA, go to **SLAs**.
2. Create a new SLA or edit an existing one.
3. In the **SLA Goals** step, add or edit a goal.
4. In **Goal Target Type**, select **Assets-based Duration**.
5. Configure the **Assets object field** and **Duration attribute** as described in [**Configure Assets-based SLA goals**](/cms_trial/space/TTSC/4002709817/Configure+Assets-based+SLA+goals/).
6. Under **Calendar**, select **Use the calendar from Assets**.
7. In the calendar attribute field, enter the path to the attribute that references the calendar object.

   For example, if the attribute is named `SupportCalendar`, enter `$.SupportCalendar`.

## Step 5: Preview and verify your configuration

1. In **Preview with an asset**, enter the key of an Assets object.
2. Click **Preview**.
3. Verify that Time to SLA retrieves both the expected duration and calendar.

If the referenced Assets object is not linked to a Time to SLA calendar, the preview displays an error. Return to the **Calendars** page and establish the missing link before continuing.

1. Save the goal and complete the SLA configuration.

To verify the configuration, open a Jira work item that matches your SLA and select an asset in the Assets custom field. Check the SLA panel to ensure that the expected target and calendar are applied.

## Example

Consider an organization that operates three data centers with different resolution targets and regional support hours.

| Asset | Duration attribute | Calendar reference |
| --- | --- | --- |
| Frankfurt data center | 4h | Germany |
| Virginia data center | 2h | US East |
| Singapore data center | 8h | Singapore |

The organization configures a single SLA goal using:

- **Goal Target Type:** Assets-based Duration
- **Duration attribute:** `$.ResolutionTarget`
- **Calendar:** Use the calendar from Assets
- **Calendar attribute:** `$.SupportCalendar`

When a work item is associated with the Frankfurt data center, Time to SLA applies a four-hour resolution target calculated according to the Germany Calendar.

When a work item is associated with the Virginia data center, Time to SLA applies a two-hour resolution target calculated according to the US East Calendar.

This allows the organization to maintain its asset-specific service requirements in Assets while managing calendar settings centrally in Time to SLA.

## Related pages

- [Configure Assets-based SLA goals](/cms_trial/space/TTSC/4002709817/Configure+Assets-based+SLA+goals/)
- [Calendars](https://appfire.atlassian.net/wiki/spaces/TTSC/pages/35750012)