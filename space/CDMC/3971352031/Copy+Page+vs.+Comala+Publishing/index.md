# Copy Page vs. Comala Publishing

## Overview

The **Copy Page** trigger action in Comala Document Management and [Comala Publishing](https://support.appfire.com/space/CPCL/646251524/Get+started+with+Comala+Publishing+for+Cloud) provide different ways to make approved content available to readers in Confluence.

- **Copy Page:** A workflow trigger action in Comala Document Management that automatically copies pages to one or more destinations. It lets you select which page elements to copy and preserve workflow state, metadata, and Document Activity on the target page. It doesn't require Comala Publishing.
- **Comala Publishing:** Supports publishing and synchronization of content between Confluence spaces at both page and space levels.

The Copy Page action focuses on workflow-driven copying and preserving document control information, while Comala Publishing provides broader content synchronization and reporting capabilities.

The following comparison explains the key differences to help you choose the solution that meets your requirements.

## Key differences

✅ Supported | ❌ Not supported | ⚠️ Supported with limitations

| Capability | Copy Page | Comala Publishing |
| --- | --- | --- |
| **Page-level publishing** | ✅ Supports copying individual pages through workflow triggers. | ✅ Supports page-level publishing and synchronization. |
| **Space-level publishing** | ❌ Not supported. | ✅ Supports space-level publishing and synchronization. |
| **Workflow information preservation** | ✅ Can preserve workflow state, metadata, and Document Activity as read-only information on the target page. | ❌ Doesn't provide equivalent preservation of workflow information and approval history. |
| **Synchronization and ongoing updates** | ⚠️ Updates the target page when the configured workflow trigger runs again. | ✅ Supports synchronization between source and target content independently of workflow events. |
| **Synchronization status reporting** | ❌ Not supported. | ✅ Provides a synchronization status report to monitor publishing and synchronization. |
| **Navigation from source to target** | ✅ Supported. | ✅ Supported. |
| **Navigation from target to source** | ❌ Not supported. | ✅ Supported. |
| **Multiple destinations** | ✅ Supports up to five target locations in a single trigger action. | ❌ Supports one-to-one synchronization only. |
| **Copy configuration options** | ✅ Lets you select which page elements to copy, including attachments, labels, content properties, custom content, and restrictions. | ⚠️ Provides publishing and synchronization configuration options with less control over individual page elements. |

## When to use Copy Page

Use the Copy Page action when you need to:

- Copy approved content as part of a Comala Document Management workflow.
- Preserve workflow state, metadata, and Document Activity for auditing and traceability.
- Copy a page to multiple destinations.
- Control which page elements are included in the copy.

For example, you can keep working drafts in one space and automatically copy approved policies to another space where readers access the latest approved versions.

## When to use Comala Publishing

Use Comala Publishing when you need to:

- Publish and synchronize content at the page or space level.
- Synchronize source and target content independently of workflow events.
- Monitor synchronization status using a report.

Comala Publishing is suitable when you need broader content synchronization and reporting capabilities and don't need to preserve workflow state, metadata, or Document Activity on target pages.

The two solutions serve different purposes and aren't direct replacements for each other.

## Related pages

- [Copy Page trigger action](/cms_trial/space/CDMC/2193950590/copy-page/)
- [Publish Page trigger action](/cms_trial/space/CDMC/2193950517/publish-page/)
- [Separate draft and approved content with the Copy Page action](/cms_trial/space/CDMC/3971842800/Separate+draft+and+approved+content+with+the+Copy+Page+action/)