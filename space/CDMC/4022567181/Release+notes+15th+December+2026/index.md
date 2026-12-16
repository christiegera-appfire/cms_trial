# Release notes 15th December 2026

**Release date**: December 15, 2026

This page outlines the updates included in the latest release of Comala Document Management Cloud.

**Release Version:** 56.4.0

---

## New features

### Approval due dates and reminders

You can now configure an optional due date for each approval in the Workflow Builder. Reviewers can see the due date and the number of calendar days remaining in the workflow State Dialog. A tooltip displays the exact due date.

You can also enable **Send daily email reminders** to notify pending reviewers about upcoming deadlines. When enabled, daily reminders start three days before the due date and continue until reviewers submit their decisions or the approval is completed. This option is disabled by default.

For more information, see [Approvals](https://support.appfire.com/space/CDMC/2193195490/Approvals).

### Rolling releases and new app permissions

Comala Document Management now uses rolling releases, so your Confluence site automatically receives the latest app version without requiring manual app updates.

When an update introduces new app permissions, a banner appears in relevant areas of Comala Document Management, including Global Admin, Space Admin, the Workflow Builder, and Document Activity. The banner alerts users that additional permissions are required, lists only the permissions that haven't been approved, and identifies the affected functionality.

![image-20261215-141114.png](/cms_trial/assets/29ba572a-cbfa-4d0f-9537-553fe3d8891d.png)

You can dismiss the banner using the **x** in the top-right corner. It won't appear again for that user.

To enable all app features, a Confluence administrator must approve the new permissions:

1. Go to the **Connected Apps** administration page in Confluence.
2. Select **Comala Document Management**.
3. Click **Update** in the top-right corner.
4. Review the new permissions in the confirmation dialog and click **Update** again to approve them.

If the new permissions aren't approved, you still receive new features, improvements, and bug fixes as they are released. However, some features may be unavailable or have limited functionality.

If you don't have Confluence administrator permissions, ask your Confluence administrator to approve the update.

For more information, see [How to accept new app permissions](https://apps.appf.re/cdm-permission-banner).

---

## Bug fixes

The following issues are fixed in this release:

### Approval due dates

Fixed-date approval deadlines now expire at the end of the selected UTC calendar day. This allows reviewers to complete their approval during the selected date.

### Approval reminders

When an approval due date references a page-scoped workflow parameter that has no value on the page, CDM skips the reminder cycle. This prevents reminder emails from being sent when the approval has no resolved due date.

### Document Activity

Document Activity no longer reports label trigger actions as successful when they don't make any changes. Examples include:

- **Remove labels** when the specified label isn't present on the page, such as after a manual state override.
- **Clean labels** when the page has no labels to remove.
- **Add labels**, **Remove labels**, or **Clean labels** when configured to include child pages, but the page has no child pages.
- **Label** trigger actions that run on content other than a page, where no changes are made.

---

**Questions and feedback**

- Explore exciting features, pricing updates, reviews, and more on the [Marketplace](https://marketplace.atlassian.com/apps/142/comala-document-management?hosting=cloud&tab=overview).
- Stuck with something? Raise a ticket through our [support portal](https://appf.re/support).
- Do you love using our app? Let us know what you think [here](https://marketplace.atlassian.com/apps/142/comala-document-management?hosting=cloud&tab=reviews).

**Credits**

Thank you to our valued customers! Your incredible support and feedback inspire us to improve continuously. We appreciate your trust in Appfire's Comala Document Management Cloud!