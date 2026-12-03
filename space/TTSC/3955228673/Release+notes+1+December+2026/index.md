# Release notes 1 December 2026

**Release date**: December 1, 2026

This page outlines the updates included in the latest release of Time to SLA for Jira Cloud.

---

## Enhancements

### More flexible comment-based SLA conditions

We've enhanced the **Comment is made** SLA condition to give you greater control over how comments affect your SLAs in Jira Service Management (JSM).

You can now:

- **Filter by comment visibility:** Trigger SLA conditions based on public comments, internal notes, or both.
- **Target customers:** Trigger SLA conditions based on comments from JSM customers, including portal-only customers, without relying on Jira groups.
- **Include or exclude groups and roles:** Configure conditions based on whether the comment author belongs to a specific group or project role.

These enhancements are available for SLA start, pause, end, and reset conditions. For example, you can configure a response-time SLA to start when a customer adds a comment and stop when an agent responds publicly, without internal notes interrupting the timer.

### UI improvements to SLA recalculation and cloning

We've refined the **Recalculation** page and the SLA cloning dialog for a more consistent experience with Jira. Long text is now truncated to keep the interface readable, with the full text available on hover. We've also simplified the recalculation interface by removing the progress bar.

---

## Bug fixes

The following bugs are fixed in this release:

- Fixed an issue where an SLA timer could continue running even after its end condition was met when multiple SLA events occurred in quick succession.
- Fixed an issue that could interrupt bulk SLA calculations when processing large volumes of event data.
- Fixed an issue where removing an SLA from the selection on the **Recalculation** page did not update the recalculation scope.

---

**Questions and feedback**

- Explore exciting features, pricing updates, reviews, and more on the [Marketplace](https://marketplace.atlassian.com/apps/1211843/time-to-sla?tab=overview&hosting=cloud&utm_source=appfire.com&utm_medium=solutions&utm_campaign=Time-to-SLA).
- Stuck with something? Raise a ticket with our [support team](https://appf.re/support).
- Do you love using our app? Let us know what you think [here](https://marketplace.atlassian.com/apps/1211843/time-to-sla?tab=reviews&hosting=cloud&utm_source=appfire.com&utm_medium=solutions&utm_campaign=Time-to-SLA).

**Credits**

Thank you to our valued customers! Your incredible support and feedback inspire us to improve continuously. We appreciate your trust in Time to SLA!