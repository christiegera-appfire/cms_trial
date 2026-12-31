# Asset commitments

Asset commitments allow you to measure the availability, downtime, and reliability of assets against defined performance targets.

Unlike traditional SLAs, which track the time spent on Jira work items, asset commitments evaluate the operational performance of assets over a specified period using their status history in Assets.

## Types of asset commitments

Time to SLA provides three asset commitment templates.

| **Commitment** | **What it measures** | **Example commitment** |
| --- | --- | --- |
| **Asset availability** | The percentage of time an asset is available during the measurement period. | Maintain at least 99.9% availability over the last 30 days. |
| **Asset downtime** | The total time an asset is unavailable during the measurement period. | Allow no more than 5 hours of downtime per month. |
| **Asset reliability** | The number of times an asset becomes unavailable during the measurement period. | Allow no more than 3 failures over the last 30 days. |

You can use these commitment types to evaluate different aspects of asset performance. For example, an asset may meet its availability commitment despite experiencing frequent short outages that cause it to exceed its reliability commitment.

![Asset Status Dashboard_ 30-Day Overview.png](/cms_trial/assets/fb5017b6-fca0-4db2-82c7-44c5e2880d6b.png)

## How asset commitments work

Time to SLA identifies the asset associated with a Jira work item through an Assets object custom field and evaluates its performance using the asset's status history.

Asset commitment measurements depend on the following settings:

### Down statuses

Down statuses determine when an asset is considered unavailable. For example, your Assets schema may contain the following statuses:

- In Service
- Degraded
- Down
- Maintenance
- Closed

When configuring an asset commitment, you specify which statuses indicate downtime. This allows you to define availability according to your organization's operational requirements.

For example, if you consider planned maintenance an acceptable interruption, you can exclude the Maintenance status from your down statuses.

### Measurement period

The measurement period determines the time range over which asset performance is evaluated.

You can choose between:

- **Rolling period** - A continuously moving time window, such as the last 30 days.
- **Fixed period** - A time window with defined start and end dates, such as January 1 to January 31.

Use rolling periods to evaluate ongoing asset performance and fixed periods to evaluate commitments within a specific reporting or contractual period.

### Calendar

The selected calendar determines which working hours are included in asset commitment calculations.

For example, you can use:

- A 24/7 calendar to evaluate assets that must remain operational at all times.
- A business hours calendar to evaluate assets that are required to be available only during working hours.

An outage outside the applicable calendar may not count toward the commitment.

### Minimum data requirement

New assets or assets with limited status history may not have enough data for a meaningful compliance evaluation.

The minimum data requirement determines how much time an asset must have been in scope before Time to SLA can evaluate its compliance.

Until this requirement is met, the asset commitment displays **Collecting data**. Breaches of absolute limits can still be displayed immediately.

## Asset commitments vs. traditional SLAs

Although both are configured in Time to SLA and displayed in the SLA panel, they measure different aspects of service performance.

|  | **Traditional SLAs** | **Asset commitments** |
| --- | --- | --- |
| Measurement | Work item performance | Asset performance |
| Data source | Jira work item events and conditions | Assets status history |
| Target | Duration or deadline | Availability, downtime, or failure threshold |
| Measurement scope | SLA cycle | Rolling or fixed period |
| Start and stop conditions | Required | Not applicable |
| Results | SLA panel | SLA panel |
| Reports and notifications | Supported | Not supported |

You can use traditional SLAs alongside asset commitments to understand both how effectively your team handles incidents and how reliably the affected assets perform.

## Limitations

- Asset commitment calculations rely on status changes recorded in Assets. Time to SLA does not independently detect outages or monitor infrastructure.
- Asset commitment results are currently available in the SLA panel on Jira work items.
- Reports and notifications are not currently supported for asset commitments.

These limitations do not apply to traditional SLAs that use Assets-based durations or calendars.

## Get started

- [**Configure an asset commitment**](/cms_trial/space/TTSC/4003594264/Configure+an+asset+commitment/) - Define a performance target, measurement period, calendar, and down statuses.
- [**Understand asset commitment results**](/cms_trial/space/TTSC/4003627030/Understand+asset+commitment+results/) - Interpret compliance statuses, review downtime history, and understand how asset performance is calculated.