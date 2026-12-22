# Content expiry workflow

## Overview

The **Content expiry workflow** is designed to keep your content up to date. It builds on the Basic Approval workflow: approved pages expire after a set period so they can be reviewed again. It ensures regular checks for accuracy and relevance, reducing the risk of outdated information. Customizable expiration periods and email notifications enhance usability, making it a valuable tool for maintaining high-quality documentation.

The expiration time is set to five months by default. It can be modified for all pages in the space or adjusted for individual pages after they are *approved*.

## Workflow states

The content expiry workflow consists of four states:

**Review**: The page is awaiting review.

**Rejected**: The page was reviewed and rejected.

**Approved**: The page has been approved. Once the deadline is reached, this state will automatically transition to **Expired**.

**Expired**: The page has passed its expiration date. If the content is still valid, you can reapprove it.

Image — asset pipeline pending  
Comala content expiry workflow state diagram

Each time the page is edited in either the ***Approved***, ***Rejected,*** or ***Expired*** state, the workflow transitions back to the ***Review***state (an **updated** transition).

## Approved state expiry

Pages in the **Approved** state have an expiry due date. The workflow dialog box in the **Approved** state displays the expiry date.

Image — asset pipeline pending  
Approved workflow dialog showing the expiry date.

Once this due date period has passed, the page transitions to the **Expired** state.

Image — asset pipeline pending  
Expired workflow dialog showing Approve and Reject actions.

If you edit content in the **Expired** state and save the changes, the workflow automatically moves the page to the **Review** state.

You can also review content directly in the **Expired** state:

- If the content is **outdated** or needs updates, selecting **Reject** moves it to the **Rejected** state.
- If the content is still **relevant and accurate**, selecting **Approve** returns it to the **Approved** state.

## Edit the due date

You can edit the expiration date when the content is **approved**.

To edit the due date:

1. Click the expiry clock icon in the workflow dialog.

1. Image — asset pipeline pending  
   image-20260619-174858.png

   Select the current expiry date to open the calendar.

   Image — asset pipeline pending  
   Calendar for selecting a new expiry date.

1. Choose a date and click **Save** to change the **Approved** state expiry date.

## Parameters

The **expiration** workflow parameter sets the due date. By default, it’s set to five months after the page moves to the **Approved** state.

To edit the expiration parameter:

1. Under **Space Apps**, select **Comala document management** in your Confluence space.
2. Choose the **@ Parameters** option to open the **Parameters** dialog box. This optionis displayed only when the workflow is enabled in the dashboard.

   Image — asset pipeline pending  
   Parameters page showing the expiry workflow parameter.

1. Update the expiration date as required in the **Parameters** dialog box.

   Image — asset pipeline pending  
   Parameters dialog for editing the expiry value.

## Available expiration date formats

You can configure the expiration period using different formats, including:

- **Period of time:** Years, months, hours, or minutes (for example, "5 months").
- **Fixed date:** A specific date on the calendar.
- **ISO 8601 duration:** `P1Y6M` (1 year and 6 months).
- **Value reference:** Use another workflow parameter to dynamically set the expiration date.

  Image — asset pipeline pending  
  Example of supported expiry date formats in the Parameters dialog.

The value set in the **space configuration** is applied when a workflow is first added to a page or blog post. Updating the value later in the space configuration won’t affect pages where the workflow has already been applied. Those pages will keep using the original value.