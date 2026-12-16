# Workflow state dialog

## Overview

The workflow state dialog helps you track and manage workflow applied to a page or blog post. All workflow actions are accessed and performed from this dialog.

- The dialog displays the workflow name and enables you to view state transitions, manage approvals and rejections, and update workflow parameters.
- You can also view current workflow details, document activity, and view the last approved version of the page.
- Space Administrators can bypass workflow rules and override the current document state.

To open the workflow state dialog on any Confluence page, click the **Document Management** status indicator in the page byline.

![Workflow state dialog showing the current workflow, state flow, reviewers, and actions.](/cms_trial/assets/4726848b-cfdd-4fb6-b7aa-07354b21819c.png)

## **Workflow details**

- The dialog displays the name of the active workflow, for example, *Basic Approval Workflow*. To view the workflow details, click the workflow name.

  ![Workflow state dialog with the Basic Approval Workflow link highlighted.](/cms_trial/assets/b63f0427-88c3-47d0-b2ec-a9e7731bd352.png)
- This opens a full visual diagram of the entire workflow structure.

  ![Workflow diagram showing all workflow states and transitions.](/cms_trial/assets/b03efc72-43c1-4456-863a-bd50608a75b1.png)

## Visual state flow

The visual state-flow diagram shows the current state and available transitions for the next state.

- Hover over **Next State** to view the available transition states, and hover over the state icon to view the tooltip.

  ![Workflow state diagram with available next-state transitions](/cms_trial/assets/214c03c8-d6b7-4837-8593-f7aab101b516.png)

## **Reviewers and approvals**

1. To add reviewers for approval, in the workflow state dialog, click **Assign**.
2. The *Assign to* dialog opens. You can search for a user, add multiple reviewers, include a comment, and click **Save**.

   ![Add reviewers for approval](/cms_trial/assets/a257def5-cb75-415f-bb6b-957e81c6c665.png)
3. The dialog displays the assigned reviewer. You can add multiple reviewers if required.

   ![Reviewer assigned](/cms_trial/assets/b17c1e15-b98a-447d-a455-6046dc2215d1.png)
4. To view the approval details, click any reviewer.
5. **Multi-stage approvals**: If a workflow requires multiple progressive approval stages, the dialog displays a carousel. You can add multiple reviewers for each approval stage.

   ![Multi-stage approval workflow showing multiple approval stages in the carousel.](/cms_trial/assets/aac39bb0-0530-4e34-90bc-1754a535fca6.gif)
6. Approvers can **Approve** or **Reject** and include comments. To add a comment, click **Comment** at the bottom left of the dialog.

   ![Basic Approval Workflow panel with Reject and Approve buttons.](/cms_trial/assets/341bc735-060d-41e6-bda3-58cda0f54d0d.png)

### Approval due date

When an approval has a configured due date, the workflow state dialog displays a due date indicator next to the approval name. The indicator shows a calendar icon and the number of calendar days remaining until the due date.

Hover over the due date indicator to view the approval deadline and its status:

- **Upcoming due date:** The indicator displays the number of days remaining. The background is gray when more than three days remain and orange when three days or fewer remain. For example, *Due Dec 19, 2026 – 3 days left*.

  ![image-20261216-051418.png](/cms_trial/assets/70d2ebb4-b603-4498-be91-b1f9ccd61537.png)
- **Due today:** The indicator displays 0 with an orange background. For example, *Due Dec 16, 2026 – due today*.

  ![image-20261216-051353.png](/cms_trial/assets/9bb24bae-8db5-46b5-9768-0bda1f99d640.png)
- **Overdue:** The indicator displays a red calendar icon without a day count. For example, *Due Dec 16, 2026 – Overdue*.

  ![image-20261216-051301.png](/cms_trial/assets/7fc13b9d-4369-4f7d-ab1a-8cbaa5824c9d.png)

When an approval has a due date and is still open, anyone who can view the content and open the workflow state dialog can see the approval due date and time remaining, even when daily email reminders are disabled. The indicator isn't displayed when the approval is completed or doesn't have a valid due date.

Reviewers can still approve or reject the content after the due date.

For information about configuring approval due dates and email reminders, see [Due date and reminders](/cms_trial/space/CDMC/2193195490/Approvals/).

## Actions menu

The workflow state dialog actions provide several options based on the workflow state and type. To view the options, click the **Actions** menu (**⋯**) in the top-right corner.

![Workflow state dialog Actions menu.](/cms_trial/assets/13fd99b9-fe1b-4f45-ad0e-6e8e87b6b4f2.png)

- **Current Workflow**: Displays a visual diagram of the current workflow.
- **State Description**: Displays the current workflow state description. You can also view the state description by clicking the show state description icon (▢) in the dialog.
- **Document Activity**:Displays a summary of workflow-related actions on the page, including who approved, rejected, or changed states and when. Refer to the [document activity report](/cms_trial/space/CDMC/2193162907/Document+activity+(document-level)/).

  ![Document activity](/cms_trial/assets/1fc31eb8-394e-4ec2-8910-317bc8f469f3.png)
- **View Approved Version**: Displays the latest approved version of the page.
- **Override State**:

  - This option is only available to Space Administrators who have page edit permissions. Otherwise, the option is disabled.
  - It bypasses all workflow rules and overrides the page's current state.
  - Every override is recorded in the **Document Activity** log.

    ![Override State dialog showing state change options with Approved selected.](/cms_trial/assets/edb90f8b-3220-4d83-8a4d-88e75c48e35c.png)

--

When a page-level workflow is applied, the **Actions** menu includes two additional options:

- **Page Parameters**: View and edit workflow parameter values for the page. See [Parameters](/cms_trial/space/CDMC/2192837939/Parameters/) for more details.

  ![Page Parameters dialog for viewing and editing workflow.](/cms_trial/assets/334748c0-a9ad-416d-900a-942d65eef504.png)

- **Remove Workflow**: Remove the workflow from the current page. Space-level workflows can’t be removed from individual pages.

  ![Remove Workflow confirmation dialog for a page-level workflow.](/cms_trial/assets/7f0d09ed-8367-4059-bf54-032a53f6924f.png)