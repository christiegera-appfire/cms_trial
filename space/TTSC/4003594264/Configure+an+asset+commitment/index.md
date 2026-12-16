# Configure an asset commitment

Configure an asset commitment to track the availability, downtime, or reliability of assets associated with Jira work items.

## Before you begin

Ensure that:

- An Assets object custom field is available in the spaces you want to track.
- Your Assets objects have a Status attribute with statuses that reflect their operational state.

## Step 1: Create an asset commitment

1. In Time to SLA, go to **SLAs** and click **+ SLA**.
2. Select the option to create an SLA from a template.
3. Choose one of the following templates and click **Use template**:

   - **Asset availability**
   - **Asset downtime**
   - **Asset reliability**
4. Enter a name and, optionally, a description.
5. Select the spaces where you want to track the commitment.
6. In **Goal Calendar**, select the calendar that defines when asset performance is measured.
7. In **Assets object field**, select the Assets custom field that identifies the asset to measure.
8. Configure the **Threshold** based on the selected commitment type.

| **Commitment type** | **Example threshold** |
| --- | --- |
| Asset availability | At least 99.9% |
| Asset downtime | At most 5h |
| Asset reliability | At most 3 failures |

1. In **Time period**, select the measurement period:

   - **Rolling**: Enter a duration, such as `30d`, to evaluate performance over a moving time window.
   - **Fixed**: Specify the start and end dates of the measurement period.
2. Set **Minimum data before a verdict** to determine how much time an asset must have been in scope before its compliance can be evaluated.  
   By default, Time to SLA calculates this value based on 25% of the measurement window. You can adjust it to suit your requirements.
3. Select the Assets statuses that indicate the asset is down, such as **Down** or **Maintenance**.
4. Click **Save**.

Unlike traditional SLAs, asset commitments do not require start or stop conditions.

## Step 2: Verify your configuration

1. Open a Jira work item within the commitment's scope.
2. Select an asset in the configured Assets custom field.
3. Check the asset commitment card in the SLA panel.

The card displays the measured value, commitment target, measurement period, and compliance status.

To review the asset's downtime history, click the three-dot menu on the commitment card and select **Show history**.

For more information, see [**Understand asset commitment results**](/cms_trial/space/TTSC/4003627030/Understand+asset+commitment+results/).