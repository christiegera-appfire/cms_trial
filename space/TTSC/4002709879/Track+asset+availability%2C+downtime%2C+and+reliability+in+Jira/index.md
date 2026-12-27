# Track asset availability, downtime, and reliability in Jira

🤔 **Context:** Your IT team is responsible for maintaining the availability and reliability of business-critical infrastructure tracked in Assets.

🌧️ **User problem:** Your team consistently resolves incidents within SLA targets, but some assets experience recurring outages. Traditional SLAs measure incident resolution times but do not reveal whether the affected assets meet their operational commitments.

☔ **Solution:** Use asset commitments in Time to SLA.

With asset commitments, you can measure infrastructure performance using the status history recorded in Assets.

For example, your organization defines the following commitments for its production servers over a rolling 30-day period:

| **Commitment** | **Target** | **Actual performance** | **Res**ult |
| --- | --- | --- | --- |
| Availability | At least 99.5% | 99.86% | Compliant |
| Downtime | At most 5 hours | 1 hour | Compliant |
| Reliability | At most 3 failures | 4 failures | Not compliant |

Although the server meets its availability and downtime commitments, it experiences more failures than permitted. This helps your team identify recurring infrastructure problems that traditional SLAs alone may not reveal.

To implement this scenario:

1. Ensure your Assets objects have statuses that reflect their operational state.
2. In Time to SLA, create commitments using the **Asset availability**, **Asset downtime**, and **Asset reliability** templates.
3. Configure the thresholds, measurement periods, calendars, and statuses that indicate downtime.
4. Select an asset on a Jira work item to view its commitment results in the SLA panel.

For detailed instructions, see **Configure an asset commitment**.

You can also select **Show history** on a commitment card to review individual outages, recovery times, and additional performance metrics.

## Problem solved!

You can evaluate asset performance alongside incident SLAs, identify recurring failures, and make more informed decisions about infrastructure maintenance and replacement.

**Note:** Asset commitment results are currently available in the SLA panel. Reports and notifications are not supported for asset commitments.