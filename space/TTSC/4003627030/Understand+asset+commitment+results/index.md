# Understand asset commitment results

Asset commitment results appear in the SLA panel on Jira work items associated with an asset.

The commitment card displays:

- The measured value (availability, downtime, or number of failures).
- The asset name and object key.
- The commitment target and measurement period.
- The applicable calendar, if displayed.
- The compliance status.

## Compliance statuses

| **Status** | **Description** |
| --- | --- |
| **Compliant** | The asset meets its defined commitment. |
| **At risk** | The asset is at or approaching its permitted limit. |
| **Not compliant** | The asset does not meet its defined commitment. |
| **Collecting data** | The asset has not met the minimum data requirement for compliance evaluation. |

When a commitment displays **Collecting data**, the SLA panel indicates when a compliance verdict can be expected. A breach of an absolute limit can still be displayed before the minimum data requirement is met.

## View asset commitment history

To review an asset's performance in more detail:

1. Open a Jira work item containing an asset commitment.
2. In the SLA panel, click the three-dot menu on the commitment card.
3. Select **Show history**.

The **Asset commitment history** dialog displays the following metrics regardless of the configured commitment type:

| **Metric** | **Description** |
| --- | --- |
| Availability | Percentage of time the asset was available. |
| Downtime | Total time the asset was unavailable. |
| Failures | Number of times the asset became unavailable. |
| Longest outage | Duration of the longest outage. |
| Current status | The asset's current status in Assets. |

The **Downtime history** table lists individual outages, including when the asset went down, when it recovered, and the duration of each outage.

## How results are calculated

Time to SLA evaluates asset performance using the status history recorded in Assets, the configured down statuses, the measurement period, and the selected calendar.

### Limited asset history

If an asset's history starts after the beginning of the configured measurement period, Time to SLA measures performance from the start of the available history.

For example, if you configure a rolling period of 90 days but the asset was created 30 days ago, the measurement covers the available 30 days.

The history dialog displays the actual measurement period and an informational message explaining why it is shorter than the configured period.

### Calendar working hours

The selected calendar determines which working hours are included in asset commitment calculations.

For example, an outage that occurs entirely outside the working hours of a business hours calendar may not count toward the commitment. Using a 24/7 calendar includes all hours.

As a result, the same asset may have different commitment results depending on the calendar used.