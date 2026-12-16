# Configure Assets-based SLA goals

Use Assets-based SLA goals to dynamically determine SLA target durations based on the asset associated with a Jira work item.

Instead of defining fixed durations in Time to SLA, you can store your service requirements as attributes in Assets. Time to SLA retrieves the duration from the selected asset and uses it to calculate the SLA.

For example, you can define different resolution targets for servers based on their criticality:

| **Asset** | **Criticality** | **Resolution Target** |
| --- | --- | --- |
| Production database | Critical | 1h |
| Application server | High | 4h |
| Development server | Low | 8h |

A single SLA configuration can apply different resolution targets depending on which asset is selected on the work item.

## Before you begin

Ensure that:

- Assets is available on your Jira site.
- You have an Assets object schema containing the assets you want to use.
- An Assets object custom field is available on the work items you want to track.
- You have the necessary permissions to configure Assets and Time to SLA.

## Step 1: Prepare your Assets objects

Configure an attribute that stores the SLA target duration for each asset.

If your objects already contain an appropriate duration attribute, you can skip this step.

1. In Jira, go to **Assets** > **Schemas**.
2. Open the schema containing your assets.
3. Select the relevant object type.
4. Open the **Attributes** tab.
5. Add an attribute with the following configuration:

| Setting | Example value |
| --- | --- |
| Name | ResolutionTarget |
| Type | Default |
| Type Value | Text |

- Click **Add**.
- Open the **Objects** tab and select an object.
- Enter a valid duration in the attribute you created, such as `4h`.
- Repeat this for the other objects you want to use with your SLA.

**Important:** The attribute name is configurable. You can use an existing attribute or create one that fits your organization's naming conventions.

### Duration format

Store duration values as text using time units supported by Time to SLA.

| **Value** | **Duration** |
| --- | --- |
| `30m` | 30 minutes |
| `4h` | 4 hours |
| `2d` | 2 days |
| `2d 4h 30m` | 2 days, 4 hours, and 30 minutes |

Use the preview functionality when configuring your SLA goal to verify that Time to SLA can interpret the duration correctly.

## Step 2: Configure an Assets-based SLA goal

1. In Time to SLA, go to **SLAs**.
2. Create a new SLA or edit an existing one.
3. In the **SLA Goals** step, click **Add goal**.
4. Enter a goal name.
5. In **Goal Calendar**, select the calendar you want to use.
6. In **Goal Target Type**, select **Assets-based Duration**.
7. In **Assets object field**, select the Assets custom field that identifies the asset on your work items.
8. In **Duration attribute**, enter the path to the attribute that stores the SLA target duration.

   For example, if your attribute is named `ResolutionTarget`, enter `$.ResolutionTarget`.

### Understand attribute paths

An attribute path tells Time to SLA where to retrieve a value from the selected Assets object.

For a duration stored directly on an object, the path consists of the `$.` prefix followed by the attribute name.

| **Attribute name in Assets** | **Duration attribute in Time to SLA** |
| --- | --- |
| duration | `$.duration` |
| ResolutionTarget | `$.ResolutionTarget` |
| ResponseTarget | `$.ResponseTarget` |

Ensure that the path corresponds to the attribute configured in your Assets schema.

## Step 3: Choose a calendar

Under **Calendar**, select how Time to SLA determines the calendar for the SLA goal.

- **Use the goal calendar** – Use the calendar selected in **Goal Calendar**. The duration is retrieved from Assets, but the calendar remains the same regardless of the selected asset.
- **Use the calendar from Assets** – Retrieve both the duration and calendar based on the selected asset. This is useful when assets have different support hours, time zones, or holiday schedules.

To use the second option, you must first configure the relationship between your Assets objects and Time to SLA calendars.

For instructions, see **Configure Assets-based calendars**.

## Step 4: Preview your configuration

Before saving your goal, verify that Time to SLA can retrieve the expected values from Assets.

1. In **Preview with an asset**, enter the key of an Assets object, such as `INFRA-12`.

   You can find the object key in Assets by opening the object and locating its **Key** attribute.
2. Click **Preview**.
3. Review the retrieved duration and, if applicable, the calendar.

If the preview is successful, Time to SLA displays the retrieved values.

If the preview returns an error, check that:

- The attribute path matches the attribute in Assets.
- The selected object contains a duration value in a supported format.
- If you are retrieving the calendar from Assets, the referenced object is linked to a Time to SLA calendar.

Repeat the preview with representative assets to verify that your configuration works with different objects.

## Step 5: Complete the SLA configuration

1. Under **Applies to**, define which work items the goal applies to.
2. Click **Save**.
3. Configure the SLA conditions and any additional settings.
4. Save the SLA.

For more information, see **Define SLAs**.

## Step 6: Verify your SLA

1. Open a Jira work item that matches your SLA configuration.
2. In the Assets custom field, select an asset with a valid duration attribute.
3. Open the SLA panel.
4. Verify that the SLA uses the target duration associated with the selected asset.

For example, if the selected asset has a `ResolutionTarget` value of `4h`, the SLA uses a target of four hours, calculated according to the applicable calendar.

## What's next?

- **Configure Assets-based calendars** to dynamically apply different working hours and time zones based on the selected asset.
- **Explore Assets integration use cases** to learn how to apply asset-specific SLA goals to real-world scenarios.
- **Troubleshoot the Assets integration** if your SLA does not display the expected results.

Assets-based SLA goals support standard Time to SLA reports and notifications.