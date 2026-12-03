# Behavior and known limitations

## Overview

This page describes how the **Copy Page** action handles changes to source and target pages and outlines its known limitations.

## Page behavior

### Changing a target location

When you remove a target location from the Copy Page action, the corresponding target page no longer receives updates.

For example, a workflow copies a page to *Target A* and *Target B*. If you remove *Target B* from the configuration, the next time the Copy Page action runs:

- *Target A* receives the latest content.
- *Target B* retains its previously copied content.
- The connection to *Target B* is marked as inactive.

### Identifying a target page

After the first successful copy, the Copy Page action identifies the target page using its Confluence content ID rather than its title. Renaming the target page doesn't prevent subsequent updates.

If a page with the same title already exists in the destination space when the action runs for the first time, **Copy** is appended to the new page's title. Subsequent copy operations update that page.

### Deleting a source page

When you delete a source page:

- The connection to the target page remains active.
- Previously copied workflow state, metadata, and Document Activity remain available on the target page.
- If you restore the source page and the Copy Page action runs again, the existing target page is updated.

### Permanently deleting a source page

When you permanently delete a source page:

- The connection to the target page is marked as inactive.
- Previously copied workflow state, metadata, and Document Activity remain available on the target page.

### Deleting a target page

When you delete a target page:

- The connection to the source page is retained.
- The target page and its copied workflow information remain in the Confluence trash.
- If you restore the target page before the Copy Page action runs again, the existing target page is updated.
- If the Copy Page action runs while the target page is in the trash, a new target page is created.

### Editing a target page

Users with edit permissions can modify target pages directly in Confluence, even when the copied workflow information is frozen.

For frozen pages, whether a change is detected depends on whether it creates a new Confluence page version.

**Changes that create a new page version**

Editing the target page's title or content creates a new Confluence page version.

- The page byline indicates that the content has been modified since it was copied.
- The **Workflow State** dialog displays a warning and identifies the last copied page version.
- The modification isn't recorded in the target page's Document Activity.

**Changes that don't create a new page version**

Changes to labels or attachments don't create a new Confluence page version. These changes aren't detected, and no warning is displayed.

**Warning:** Direct changes to the copied page content are overwritten the next time the Copy Page action updates the target page. To prevent unintended changes, restrict editing permissions in the destination space and make content changes on the source page instead.

## Known limitations

### Unsupported content types

The Copy Page action doesn't support the following content types:

- **Space home pages:** Confluence space home pages don't support the workflow byline.
- **Blog posts:** The Confluence API used by the Copy Page action doesn't support copying blog posts.
- **Live pages:** The Copy Page action doesn't support Confluence live pages.

### Pages with large or multiple attachments

Copying pages with many attachments or particularly large attachments may time out and cause the action to fail.

### Target locations

- The source and target pages must be in the same Confluence instance.
- A single Copy Page action supports up to five target locations.

## Related pages

- [Copy Page trigger action](/cms_trial/space/CDMC/2193950590/copy-page/)