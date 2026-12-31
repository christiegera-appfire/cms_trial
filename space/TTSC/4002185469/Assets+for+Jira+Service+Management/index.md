# Assets for Jira Service Management

Time to SLA integrates with Assets in Jira Service Management to help you connect your service level agreements (SLAs) with your asset and configuration management data.

Whether you manage IT infrastructure, business services, or physical equipment, you can use the integration to:

- **Set asset-specific SLA targets** - Automatically determine SLA durations and calendars based on the asset associated with a work item, without maintaining separate SLA configurations for each asset.
- **Track asset performance** - Measure asset availability, downtime, and reliability against defined commitments using historical asset status changes.

## Assets-based SLA goals

Use Assets attributes to dynamically determine SLA targets and calendars. Instead of defining fixed targets in Time to SLA, you can store your service requirements in Assets and apply them to work items based on the selected asset.

![image-20261209-132859.png](/cms_trial/assets/9c556e95-8d57-4869-aef6-d98232b02749.png)

For example, an organization operating data centers across multiple regions can manage different resolution targets and support hours within a single SLA configuration.

| **Asset** | **Resolution target** | **Support calendar** |
| --- | --- | --- |
| Frankfurt data center | 4 hours | Germany |
| Virginia data center | 2 hours | US East |
| Singapore data center | 8 hours | Singapore |

When an asset is selected on a Jira work item, Time to SLA retrieves the corresponding duration and, if configured, applies the associated calendar.

With Assets-based SLA goals, you can:

- Centralize service requirements in your configuration management database (CMDB).
- Set different SLA targets based on asset criticality, location, or service requirements.
- Apply region-specific working hours, time zones, and holidays.
- Reduce the number of SLA configurations you need to maintain.

## Asset commitments

Traditional SLAs measure how effectively your team responds to and resolves work items. Asset commitments measure how well the underlying assets perform over time.

![Time Resolution and Asset Reliability Dashboard.png](/cms_trial/assets/080b97e5-3d77-4e21-854d-dabdec905349.png)

For example, your team may consistently resolve incidents within its SLA targets, while the affected server continues to experience frequent outages. Asset commitments help you identify this difference by measuring the server's operational performance independently of individual incident resolution times.

Time to SLA supports three types of asset commitments:

| **Commitment** | **What it measures** | **Example target** |
| --- | --- | --- |
| **Asset availability** | The percentage of time an asset is available during a defined period. | At least 99.9% availability over the last 30 days. |
| **Asset downtime** | The total time an asset is unavailable during a defined period. | No more than 5 hours of downtime over the last 30 days. |
| **Asset reliability** | The number of times an asset becomes unavailable during a defined period. | No more than 3 failures over the last 30 days. |

Time to SLA evaluates these commitments using the asset's status history in Assets and displays the results directly in the SLA panel on associated Jira work items.

Unlike traditional SLAs, asset commitments do not require start or stop conditions.

Time to SLA relies on status changes recorded in Assets. It does not independently detect asset outages or monitor infrastructure.

## Before you begin

To use the Assets integration, ensure that:

- Assets is available on your Jira site.
- You have an object schema containing the assets you want to use.
- An Assets object custom field is available on the relevant Jira work items.
- You have the necessary permissions to configure Assets and Time to SLA.

Depending on the capability you want to use, your Assets objects must also contain the appropriate duration attributes, calendar references, or status information.

For more information about configuring Assets, refer to the [Atlassian Assets documentation](https://support.atlassian.com/assets/docs/what-is-assets-in-jira-service-management-cloud/).

Asset commitments are currently available only in the SLA panel on Jira work items. Reports and SLA Actions (including notifications) are not supported for asset commitments.

Assets-based SLA goals, including durations and calendars retrieved from Assets, support standard SLA reporting and notifications.

## Explore use cases

Learn how to apply the Assets integration to real-world service and asset management scenarios.

- **Manage SLAs across multiple regions** - Apply different SLA targets and support calendars based on asset location.
- **Set SLA targets based on asset criticality** - Apply stricter service commitments to business-critical infrastructure.
- **Track asset availability, downtime, and reliability** - Evaluate infrastructure performance beyond traditional incident management SLAs.

## Get started

- [Configure Assets-based SLA goals](/cms_trial/space/TTSC/4002709817/Configure+Assets-based+SLA+goals/)
- [Asset commitments](/cms_trial/space/TTSC/4001956341/Asset+commitments/)