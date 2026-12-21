# 7.5.0 Release notes

**Release date:** December 21, 2026

Power Scripts for Jira Cloud 7.5.0 includes security enhancements and bug fixes that improve the accuracy of comment retrieval functions and the reliability of incoming email processing.

## Security feature

- Strengthened application security by updating key dependencies.

## Bug fixes

This release includes the following fixes:

- Fixed an issue where the `getAllCommentIds` and `getLastComment` functions returned incorrect results for issues with more than 100 comments.
- Fixed an issue with the Incoming Mail Handler to correctly process nested multipart emails, handle text encodings, and read sent and received dates. The handler now skips malformed messages to prevent them from blocking the processing of other incoming emails.

**Questions and feedback**

- Explore features, pricing, and reviews on the [Marketplace](https://marketplace.atlassian.com/apps/43318/power-scripts-jira-workflow-automation?tab=overview).
- Stuck with something? Raise a ticket through our [support portal](https://appf.re/support).
- Do you love using our app? Let us know what you think [here](https://marketplace.atlassian.com/apps/43318/power-scripts-jira-workflow-automation?tab=reviews).

**Credits**

Thank you to our valued customers! Your incredible support and feedback inspire us to improve continuously. We appreciate your trust in Power Scripts for Jira Cloud!