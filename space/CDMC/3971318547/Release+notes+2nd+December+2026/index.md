# Release notes 2nd December 2026

**Release date**: December 2, 2026

This page outlines the updates included in the latest release of Comala Document Management Cloud.

**Release Version:** 56.2.0

---

## New features

### Enhanced Copy Page trigger action

The [Copy Page](/cms_trial/space/CDMC/2193950590/copy-page/) trigger action now lets you preserve workflow state, metadata, and Document Activity when copying pages to one or more destinations.

This enhancement helps you keep working drafts separate from approved content while retaining document control information for auditing and traceability.

When you choose to copy **Full Comala Document Management data**, the target page becomes a frozen page. Readers can view the copied workflow state and Document Activity as read-only information, but workflow transitions aren't available.

For a practical example, see [Separate draft and approved content with the Copy Page action](/cms_trial/space/CDMC/3971842800/Separate+draft+and+approved+content+with+the+Copy+Page+action/).

### **New workflow trigger event: Attachment removed**

The `on-attachment-removed` trigger event runs when an attachment is deleted or moved to the trash. Use this event to automate workflow actions when an attachment is removed from a page.

---

## Bug fixes

This release includes the following fixes:

### **Workflow builder**

- Previously, custom workflows were no longer available in the workflow builder after saving and refreshing. Custom workflows are now retained.
- Validation messages for missing required approval fields previously displayed unresolved placeholders. These messages now correctly display the approval name, workflow state, and field name.

### **Document Activity macro**

Fixed an issue where the Document Activity macro displayed more entries than the configured maximum when exported using Scroll PDF Exporter.

### **Space Document Report**

The Space Document Report CSV export now includes the **Expiration** column, which was missing from the exported file.

---

**Questions and feedback**

- Explore exciting features, pricing updates, reviews, and more on the [Marketplace](https://marketplace.atlassian.com/apps/142/comala-document-management?hosting=cloud&tab=overview).
- Stuck with something? Raise a ticket through our [support portal](https://appf.re/support).
- Do you love using our app? Let us know what you think [here](https://marketplace.atlassian.com/apps/142/comala-document-management?hosting=cloud&tab=reviews).

**Credits**

Thank you to our valued customers! Your incredible support and feedback inspire us to improve continuously. We appreciate your trust in Appfire's Comala Document Management Cloud!