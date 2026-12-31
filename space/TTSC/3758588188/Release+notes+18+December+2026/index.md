# Release notes 18 December 2026

**Release date**: December 18, 2026

This page outlines the updates included in the latest release of Time to SLA for Jira Cloud.

---

## New features

### Scatterplot reports for deeper SLA performance insights

We've introduced **Scatterplot reports** in Time to SLA, giving you a visual way to analyze SLA performance, identify bottlenecks, and spot trends over time.

![image-20261210-144147.png](/cms_trial/assets/83faffbe-b479-4506-b172-8e3ec6eb4e18.png)

With two report types, you can explore your team's performance from different perspectives:

- **Workflow-based reports:** Track cycle times between selected workflow statuses to identify delays and understand how long work items take to complete.
- **SLA-based reports:** Visualize completed SLA cycles against their targets to identify breaches and see how effectively your team meets SLA commitments.

Scatterplot reports include interactive charts, percentile and trend lines, customizable filters, and breakdown tables to help you investigate outliers and compare performance across teams, priorities, and other work item fields.

![Screenshot 2026-12-10 at 15.44.10.png](/cms_trial/assets/2536ce7a-422e-4856-ac85-0febb8a7511c.png)

You can also use historical percentiles to set data-driven delivery expectations. For example, if 85% of your work items are completed within five days, you can use this insight to establish a Service Level Expectation for similar work.

Zoom in on specific periods, explore individual work items, and export report data for further analysis.

**Ready to explore?** Check out our [Scatterplot report documentation](/cms_trial/space/TTSC/3758588169/Scatterplot+reports/) to learn how to create reports and make the most of your data.

---

## Bug fixes

The following bugs are fixed in this release:

- Fixed an issue where the **SLAs** page failed to load or incorrectly displayed an empty list after migrating a large number of SLA configurations from Jira Data Center to Cloud.
- Fixed an issue where saving SLA configurations with a **Components** condition timed out on Jira sites with a large number of spaces.

**Note:** As part of the migration-related fix, the migration warnings dialog on the **SLAs** page is temporarily unavailable. Existing migration warning data is retained.

---

**Questions and feedback**

- Explore exciting features, pricing updates, reviews, and more on the [Marketplace](https://marketplace.atlassian.com/apps/1211843/time-to-sla?tab=overview&hosting=cloud&utm_source=appfire.com&utm_medium=solutions&utm_campaign=Time-to-SLA).
- Stuck with something? Raise a ticket with our [support team](https://appf.re/support).
- Do you love using our app? Let us know what you think [here](https://marketplace.atlassian.com/apps/1211843/time-to-sla?tab=reviews&hosting=cloud&utm_source=appfire.com&utm_medium=solutions&utm_campaign=Time-to-SLA).

**Credits**

Thank you to our valued customers! Your incredible support and feedback inspire us to improve continuously. We appreciate your trust in Time to SLA!