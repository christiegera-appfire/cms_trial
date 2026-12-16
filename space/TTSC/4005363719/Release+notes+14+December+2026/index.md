# Release notes 14 December 2026

**Release date**: December 14, 2026

This page outlines the updates included in the latest release of Time to SLA for Jira Cloud.

---

## New features

### Introducing the Assets integration

Bring your asset management and SLA tracking together with Time to SLA's enhanced integration with Atlassian Assets.

You can now dynamically determine SLA targets and calendars based on your assets and track asset performance alongside traditional SLAs, directly in Jira.

### Assets-based SLA durations

Set SLA durations dynamically [using Assets object attributes](/cms_trial/space/TTSC/4002709817/Configure+Assets-based+SLA+goals/) instead of maintaining separate SLA goals for different assets or contract tiers.

For example, you can assign different resolution targets to production databases, application servers, and development environments based on their business criticality.

### Assets-based calendars

Dynamically select SLA calendars based on [Assets object references](/cms_trial/space/TTSC/4003561501/Configure+Assets-based+calendars/). Apply the appropriate working hours, time zones, and holidays without maintaining separate SLA goals for each location or support team.

Simply link your existing Time to SLA calendars to their corresponding Assets objects.

### Asset commitments

Go beyond response and resolution times with [three new SLA goal types](/cms_trial/space/TTSC/4001956341/Asset+commitments/):

- **Asset availability:** Measure the percentage of time an asset is available.
- **Asset downtime:** Track the total time an asset is unavailable.
- **Asset reliability:** Track the number of asset failures.

Define thresholds, rolling or fixed measurement periods, and asset statuses that indicate downtime. View compliance results, historical outages, recovery times, and additional performance metrics directly in the SLA panel.

Reports and notifications are supported for SLAs using Assets-based durations and calendars but are not currently available for asset commitments.

Explore the [**Assets integration documentation**](/cms_trial/space/TTSC/4002185469/Assets+for+Jira+Service+Management/) to learn how to configure these features and discover practical use cases.

---

## Enhancements

### Assets custom fields in SLA reports

SLA reports now support native Jira Assets custom fields, allowing you to view asset information alongside SLA performance data.

### Enhanced audit logging

SLA resets, extensions, and their undo actions are now recorded in the audit log, providing greater visibility into manual SLA changes and improving accountability.

### Improved report subscription security

We've strengthened permission and license validation for report subscriptions. Subscription ownership can only be transferred to eligible users, and scheduled reports are skipped if the required permissions or an active license are no longer in place.

### Improved data residency migrations

We've strengthened the data residency migration process to improve data integrity, reliability, and security when moving your Time to SLA data between regions.

---

## Bug fixes

The following bugs are fixed in this release:

- Fixed an issue where the **Reset SLA** workflow post-function did not restart or invalidate SLAs until another work item update or recalculation occurred.
- Fixed an issue where Time to SLA was incorrectly listed as ineligible for data residency in Jira administration.
- Fixed an issue that could cause SLA recalculation to fail when processing large work item change histories.
- Fixed an issue where some SLA configurations lost their space scope during large Data Center-to-Cloud migrations using the Jira Cloud Migration Assistant (JCMA).
- Fixed an issue where calendars using the Kyiv time zone did not display the correct time zone after migration from Data Center to Cloud.

---

**Questions and feedback**

- Explore exciting features, pricing updates, reviews, and more on the [Marketplace](https://marketplace.atlassian.com/apps/1211843/time-to-sla?tab=overview&hosting=cloud&utm_source=appfire.com&utm_medium=solutions&utm_campaign=Time-to-SLA).
- Stuck with something? Raise a ticket with our [support team](https://appf.re/support).
- Do you love using our app? Let us know what you think [here](https://marketplace.atlassian.com/apps/1211843/time-to-sla?tab=reviews&hosting=cloud&utm_source=appfire.com&utm_medium=solutions&utm_campaign=Time-to-SLA).

**Credits**

Thank you to our valued customers! Your incredible support and feedback inspire us to improve continuously. We appreciate your trust in Time to SLA!