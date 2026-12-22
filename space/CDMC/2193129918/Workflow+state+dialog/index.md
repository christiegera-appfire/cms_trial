# Workflow state dialog

## Overview

The workflow state dialog helps you track and manage workflow applied to a page or blog post. All workflow actions are accessed and performed from this dialog.

- The dialog displays the workflow name and enables you to view state transitions, manage approvals and rejections, and update workflow parameters.
- You can also view current workflow details, document activity, and view the last approved version of the page.
- Space Administrators can bypass workflow rules and override the current document state.

To open the workflow state dialog on any Confluence page, click the **Document Management** status indicator in the page byline.

Image — asset pipeline pending  
Workflow state dialog showing the current workflow, state flow, reviewers, and actions.

## **Workflow details**

- The dialog displays the name of the active workflow, for example, *Basic Approval Workflow*. To view the workflow details, click the workflow name.

  Image — asset pipeline pending  
  Workflow state dialog with the Basic Approval Workflow link highlighted.
- This opens a full visual diagram of the entire workflow structure.

  Image — asset pipeline pending  
  Workflow diagram showing all workflow states and transitions.

## Visual state flow

The visual state-flow diagram shows the current state and available transitions for the next state.

- Hover over **Next State** to view the available transition states, and hover over the state icon to view the tooltip.

  Image — asset pipeline pending  
  Workflow state diagram with available next-state transitions

## **Reviewers and approvals**

1. To add reviewers for approval, in the workflow state dialog, click **Assign**.
2. The *Assign to* dialog opens. You can search for a user, add multiple reviewers, include a comment, and click **Save**.

   Image — asset pipeline pending  
   Add reviewers for approval
3. The dialog displays the assigned reviewer. You can add multiple reviewers if required.

   Image — asset pipeline pending  
   Reviewer assigned
4. To view the approval details, click any reviewer.
5. **Multi-stage approvals**: If a workflow requires multiple progressive approval stages, the dialog displays a carousel. You can add multiple reviewers for each approval stage.

   Image — asset pipeline pending  
   Multi-stage approval workflow showing multiple approval stages in the carousel.
6. Approvers can **Approve** or **Reject** and include comments. To add a comment, click **Comment** at the bottom left of the dialog.

   Image — asset pipeline pending  
   Basic Approval Workflow panel with Reject and Approve buttons.

### Approval due date

When an approval has a configured due date, the workflow state dialog displays a due date indicator next to the approval name. The indicator shows a calendar icon and the number of calendar days remaining until the due date.

Hover over the due date indicator to view the approval deadline and its status:

- **Upcoming due date:** The indicator displays the number of days remaining. The background is gray when more than three days remain and orange when three days or fewer remain. For example, *Due Dec 19, 2026 – 3 days left*.

  Image — asset pipeline pending  
  image-20261216-051418.png
- **Due today:** The indicator displays 0 with an orange background. For example, *Due Dec 16, 2026 – due today*.

  Image — asset pipeline pending  
  image-20261216-051353.png
- **Overdue:** The indicator displays a red calendar icon without a day count. For example, *Due Dec 16, 2026 – Overdue*.

  Image — asset pipeline pending  
  image-20261216-051301.png

When an approval has a due date and is still open, anyone who can view the content and open the workflow state dialog can see the approval due date and time remaining, even when daily email reminders are disabled. The indicator isn't displayed when the approval is completed or doesn't have a valid due date.

Reviewers can still approve or reject the content after the due date.

For information about configuring approval due dates and email reminders, see [Due date and reminders](/cms_trial/space/CDMC/2193195490/Approvals/).

## Actions menu

The workflow state dialog actions provide several options based on the workflow state and type. To view the options, click the **Actions** menu (**⋯**) in the top-right corner.

Image — asset pipeline pending  
Workflow state dialog Actions menu.

- **Current Workflow**: Displays a visual diagram of the current workflow.
- **State Description**: Displays the current workflow state description. You can also view the state description by clicking the show state description icon (▢) in the dialog.
- **Document Activity**:Displays a summary of workflow-related actions on the page, including who approved, rejected, or changed states and when. Refer to the [document activity report](/cms_trial/space/CDMC/2193162907/Document+activity+(document-level)/).

  Image — asset pipeline pending  
  Document activity
- **View Approved Version**: Displays the latest approved version of the page.
- **Override State**:

  - This option is only available to Space Administrators who have page edit permissions. Otherwise, the option is disabled.
  - It bypasses all workflow rules and overrides the page's current state.
  - Every override is recorded in the **Document Activity** log.

    Image — asset pipeline pending  
    Override State dialog showing state change options with Approved selected.

--

When a page-level workflow is applied, the **Actions** menu includes two additional options:

- **Page Parameters**: View and edit workflow parameter values for the page. See [Parameters](/cms_trial/space/CDMC/2192837939/Parameters/) for more details.

  Image — asset pipeline pending  
  Page Parameters dialog for viewing and editing workflow.

- **Remove Workflow**: Remove the workflow from the current page. Space-level workflows can’t be removed from individual pages.

  Image — asset pipeline pending  
  Remove Workflow confirmation dialog for a page-level workflow.