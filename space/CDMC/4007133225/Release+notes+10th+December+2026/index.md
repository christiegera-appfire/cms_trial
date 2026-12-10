# Release notes 10th December 2026

**Release date**: December 10, 2026

This page outlines the updates included in the latest release of Comala Document Management Cloud.

**Release Version:** 56.3.0

---

## New features

### New workflow trigger event: Attachment changed

The new `on-attachment-changed` trigger event runs when an attachment is added, updated, or removed from a page. Use this event to automate workflow actions in response to attachment changes.

For more information, see the [on-attachment-changed trigger event](https://support.appfire.com/space/CDMC/4007231618/on+attachment+changed).

### Variable comparison condition

You can now use the **Variable comparison** condition in workflow triggers to compare a CDM variable with one or more values. Choose the `equals` or `not-equals` operator and enter literal values or references to other variables.

This lets you run workflow actions based on values such as page metadata, workflow parameters, page properties, and Confluence Smart Values.

For more information, see the [Variable comparison condition](http://apps.appf.re/variable-comparison).

### Document Metadata macros support export view

The **Document Metadata From** and **Document Metadata Get** macros now support export view. Third-party PDF export tools can retrieve and display the resolved metadata values instead of showing placeholder messages.

---

## Enhancements

### Improved trigger action feedback for Copy Page

When the **Copy Page** trigger action copies pages to multiple spaces, Document Activity now displays a separate entry for each destination.

Each entry includes relevant destination details, with clearer feedback for successful and failed actions. Publisher fallback information and error details are also displayed in the corresponding entries.

### Open page views stay in sync after external events

Open page views now refresh when external-event workflow actions update page data without changing the workflow state. This lets you see updated information, such as messages and metadata, without manually reloading the page.

---

## Bug fixes

The following issues are fixed in this release:

### Document Activity

Fixed an issue where the **State** column was empty for newly added comment entries. Document Activity now displays the workflow state that was active when the comment was added. This applies to the Document Activity view, macro, and exports.

### Workflow Builder

Fixed an issue where editing a workflow state containing approvals could remove approval settings set to `false`. This prevented the workflow from being saved. The Workflow Builder now preserves these settings when you edit a state.

---

**Questions and feedback**

- Explore exciting features, pricing updates, reviews, and more on the [Marketplace](https://marketplace.atlassian.com/apps/142/comala-document-management?hosting=cloud&tab=overview).
- Stuck with something? Raise a ticket through our [support portal](https://appf.re/support).
- Do you love using our app? Let us know what you think [here](https://marketplace.atlassian.com/apps/142/comala-document-management?hosting=cloud&tab=reviews).

**Credits**

Thank you to our valued customers! Your incredible support and feedback inspire us to improve continuously. We appreciate your trust in Appfire's Comala Document Management Cloud!