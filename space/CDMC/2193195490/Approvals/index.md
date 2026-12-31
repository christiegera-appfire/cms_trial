# Approvals

## Overview

Approvals are added to a state in a workflow using the *Approval Editor* in the *Workflow Builder Visual Editor*. One or more approvals (content review) can be added to each workflow state in a custom workflow.

## Configure an approval

To add an approval for a custom workflow:

1. Log in to your Confluence space.
2. In your Confluence space, go to *Space apps* and select **Comala Document Management**.
3. A list of existing workflows is displayed. Click **Create New Workflow** or click the **Edit** icon to edit an existing workflow.

   ![Workflow management page showing the list of existing workflows and the option to create or edit a workflow.](/cms_trial/assets/4c77e2ef-3911-4cb1-872a-5abe2d470dfa.png)
4. In the *Workflow Builder Visual Editor*, under *States*, select **State > Approval**.
5. To add a new approval, click + **Add Approval**.

   ![Workflow state configuration showing the Add Approval option for a selected workflow state.](/cms_trial/assets/c5d2b561-dc61-4791-89f9-567d4abcca61.png)

The **Add approval** dialog opens. The dialog is organized into five sections:

1. [General Settings](/cms_trial/space/CDMC/2193195490/Approvals/)
2. [Outcome criteria](/cms_trial/space/CDMC/2193195490/Approvals/)
3. [Reviewers](/cms_trial/space/CDMC/2193195490/Approvals/)
4. [Assigners](/cms_trial/space/CDMC/2193195490/Approvals/)
5. [Due date and reminders](/cms_trial/space/CDMC/2193195490/Approvals/)

![image-20261209-121939.png](/cms_trial/assets/139a3522-d847-4d9c-8c6f-01f9e8832918.png)

### **1. General Settings**

- **Approval Name:** Enter a descriptive name for the approval, for example, *Legal Review*. This field is required.

  The approval name must meet the following requirements:

  - The name must be unique within the workflow state. You can use the same name in different states.
  - The name is case-sensitive. For example, *Legal Review* and *legal review* are treated as different names.
  - The name cannot contain any of the following special characters: `? ! @ # : ; & [ ] ( ) ^ * < >`.
- **Custom Action Labels:** Rename the default **Approve** and **Reject** buttons to fit your team’s vocabulary (for example, **Sign Off** or **Needs Change**).
- **Authentication Method:** Optionally require reviewers to authenticate their decision, including via OTP. The default is *Not required*. See [E-signatures (credentials)](/cms_trial/space/CDMC/2192903044/E-signatures+(credentials)/) for details on setting up e-signature authentication.
- **Require a comment:** Require reviewers to add a comment when they approve or reject. When **Require a comment** is enabled, a reviewer cannot submit an approval or rejection without entering a comment explaining their decision. This is useful for audit trails and reviews that need a documented rationale, such as legal or compliance sign-off. This setting is off by default.

![General Settings section showing approval name, custom action labels, authentication method, and comment settings.](/cms_trial/assets/6d841191-9a95-4104-b080-adad57170d7b.png)

### **2. Outcome Criteria**

Define how many reviewers must participate and how the final decision is determined.

- **Required participation:** Choose how many assigned reviewers must decide before the approval can be finalized.

  - **All or default**: If reviewers are assigned, all of them must record a decision. If no reviewers are assigned, at least one reviewer must participate. For example, if 3 reviewers are assigned to an approval, all 3 must record a decision before the outcome is finalized. If no reviewers are assigned, at least 1 reviewer must participate.
  - **Minimum participants**: Set a **Minimum participation** number to specify how many reviewers must participate before a decision is finalized. This is useful when you have a large pool of reviewers but only need a subset to weigh in. For example, if 10 reviewers are assigned and the minimum participation is set to 3, the outcome is finalized once any 3 reviewers have recorded their decisions. The remaining reviewers don’t need to participate.

    ![Required participation settings showing the Minimum participants option and participation threshold field.](/cms_trial/assets/1fb7388d-a0e5-4a90-a448-17aa6aac240e.png)
- **Decision type:** Choose how reviewer decisions are evaluated to determine the approval outcome.

  - **Unanimity**: All participating reviewers must agree (all approve or all reject) for the decision to pass.
  - **Majority**: The decision follows the majority vote among actively participating reviewers, not the total number assigned. For example, if 5 reviewers are assigned and 3 participate, the outcome is based on the 3 active participants. If 2 approve and 1 rejects, the content is approved.
  - **Minimum approvals/rejections**: Set explicit **Minimum approvals** and **Minimum rejections** thresholds for each outcome. The approval is finalized when either threshold is met.   
    When both thresholds are configured, evaluate them independently. The first threshold reached determines the outcome.

    If both thresholds are met at the same time:

    - The majority decision takes effect when one outcome has more votes than the other.
    - If votes are evenly split, the outcome defaults to rejection.

For example, if 4 participants are required, with a minimum of 3 approvals or 1 rejection, and the first 3 reviewers approve while the last rejects, the content is still approved.

![Approval outcome settings showing minimum approval and rejection thresholds used to determine the final decision.](/cms_trial/assets/0b78a67d-4ce7-4b57-bcc8-b7a54f5e6788.png)

### **3. Reviewers**

Control who can participate in the approval, how reviewers are assigned, and whether assignments persist across review cycles.

- **Allowed reviewers:** Choose who can approve or reject a page. The following options are available:

  - **Only assigned reviewers:** Only explicitly assigned reviewers, including pre-assigned and manually assigned reviewers, can approve or reject.
  - **Assigned reviewers and editors:** Assigned reviewers and users with permission to edit the page can approve or reject.
  - **Anyone:** Any user with permission to view the page can approve or reject.

    ![Allowed reviewers settings showing options for who can approve or reject a page.](/cms_trial/assets/0c228517-4734-4a4b-bf4b-a6fb75c750ba.png)

- **Manually assign reviewers:** Allow reviewers to be added or removed through the [workflow state dialog](/cms_trial/space/CDMC/2192968161/Assign+reviewers+through+the+workflow+state+dialog/) while an approval is active.
- **Allow self-assignment:** Allow users to assign or unassign themselves as reviewers through the workflow state dialog. When disabled, users cannot assign or unassign themselves, but they can manage other reviewer assignments if they have the required permissions. This setting applies only when **Manually assign reviewers** is enabled. It is enabled by default.
- **Remember reviewers:** When enabled, manually assigned reviewers are remembered for each workflow state and approval name and automatically reassigned the next time the page enters the same approval. Approval parameter: `rememberAssignees`. Default: `false`.

  - `true` – Manually assigned reviewers are remembered and automatically reassigned in subsequent rounds of the same approval.
  - `false` – Manually assigned reviewers are not remembered for subsequent approval rounds.

  If a remembered reviewer is manually unassigned, they are removed from the remembered list and are not automatically reassigned.

Remembered reviewers are restored only if they are not listed under **Excluded reviewers** and, when an **Eligible reviewers** list is configured, are included in that list.

- **Reset approvals after update:** When enabled, approval decisions are reset to pending after the page is updated, while the assigned reviewers are kept. Only applies when the state has no update transition. Each reset is logged once per approval in the Document Activity Report. Off by default.
- **Pre-assigned reviewers:** Select users, Confluence groups, and Confluence teams to be assigned when the workflow enters the state. Members of selected groups and teams are assigned for that round. This section remains editable in the workflow builder and is applied at runtime even when **Manually assign reviewers** is disabled. If none are selected, no reviewers are pre-assigned.

  - **Pre-assigned users:** Select individual users to be automatically assigned as reviewers when the workflow enters the approval state.
  - **Pre-assigned groups:** Select Confluence groups whose members should be assigned as reviewers when the workflow enters the approval state.
  - **Pre-assigned teams:** Select Confluence teams whose members are automatically assigned as reviewers when the workflow enters the approval state.

    ![Pre-assigned reviewer settings for individual users, groups, and teams.](/cms_trial/assets/098de0a1-e433-4612-bbf4-bb5453b2d30d.png)
- **Eligible reviewers:** Specify who can approve or reject a page. You can add users, Confluence groups, and Confluence teams. Only the specified users and members of the listed groups or teams can approve or reject, unless an exclusion applies.

  Eligible reviewers don’t need to be explicitly assigned unless **Allowed reviewers** is set to **Only assigned reviewers**.

  When **Manually assign reviewers** is enabled, this list applies to manually assigned, pre-assigned, and remembered reviewers. Reviewers who aren’t eligible can’t approve or reject and are removed from reviewer assignments. They aren’t automatically replaced.

  If you leave this section empty or omit it, no additional eligibility restrictions apply.

  - **Eligible users:** Select users who can approve or reject the page, subject to the **Allowed reviewers** setting.
  - **Eligible groups:** Select groups whose members can approve or reject the page, subject to the **Allowed reviewers** setting.
  - **Eligible teams:** Select teams whose members can approve or reject the page, subject to the **Allowed reviewers** setting.

  When **Manually assign reviewers** is disabled, the **Eligible reviewers** section remains visible but disabled in the workflow builder. A tooltip explains that the settings are unavailable because manual reviewer assignment is disabled. Configured values are removed when you save the workflow.

  If a configured user, group, or team can’t be resolved, the action fails with an error.

  - ![Eligible reviewer settings for users, groups, and teams.](/cms_trial/assets/8377204b-433a-4934-9480-560a93616f84.png)
- **Excluded reviewers:** Specify who cannot be assigned as a reviewer or approve or reject a page. You can exclude users, Confluence groups, and Confluence teams. Exclusions always take precedence over other reviewer settings, regardless of whether **Manually assign reviewers** is enabled. Excluded users cannot approve or reject and are removed from manually assigned, pre-assigned, or remembered reviewer assignments.

  If no users, groups, or teams are selected, no reviewers are excluded.

  - **Excluded users:** Select users who must not be assigned as reviewers or participate in approve/reject.
  - **Excluded groups:** Select Confluence groups whose members cannot be assigned as reviewers or approve or reject.
  - **Excluded teams:** Select Confluence teams whose members cannot be assigned as reviewers or approve or reject.

    ![Excluded reviewer settings for users, groups, and teams.](/cms_trial/assets/17e73f37-cdc3-4500-bf2f-efdfb54149f3.png)

When **Manually assign reviewers** is enabled, this list applies to manually assigned, pre-assigned, and remembered reviewers. Reviewers who aren’t eligible can’t approve or reject and are removed from reviewer assignments. They aren’t automatically replaced.

**Reviewer restrictions:**

- The **Allowed reviewers** setting determines who can approve or reject a page, subject to the **Eligible reviewers** and **Excluded reviewers** restrictions.
- **Excluded reviewers** always take precedence over other reviewer settings.
- When configured, the **Eligible reviewers** list determines who can approve or reject a page, including pre-assigned, remembered, and manually assigned reviewers.
- These restrictions apply regardless of whether **Manually assign reviewers** is enabled.
- Reviewers who do not meet the eligibility or exclusion rules are removed from reviewer assignments. No replacement reviewer is automatically assigned.

![Reviewer configuration showing assignment and eligibility settings.](/cms_trial/assets/56d1f979-a949-4f01-a029-a09cce8dce77.png)

- When you add a reviewer who is excluded or not included in a configured **Eligible reviewers** list, the workflow state dialog marks that reviewer as ineligible for assignment. You cannot save the changes until you remove the ineligible reviewer. These eligibility and exclusion rules also apply when you approve or reject a page. Users who do not meet these requirements cannot approve or reject.
- If a configured user, Confluence group, or Confluence team **isn't found, the operation fails,** and an error message is displayed.

### 4. Assigners

Control who can assign or unassign reviewers in the workflow state dialog. This section applies only when **Manually assign reviewers** is enabled.

When **Manually assign reviewers** is disabled, the **Eligible assigners** and **Excluded assigners** sections remain visible but cannot be edited. A tooltip explains why these settings are unavailable. Any previously configured values are cleared when you save the workflow.

- **Eligible assigners:** Select users, groups, and teams who may manage reviewer assignments. If no users, groups, or teams are selected, any page editor may assign or unassign reviewers, subject to the assignment rules.

  - **Eligible users:** Select users who may manage reviewer assignments.
  - **Eligible groups:** Select groups whose members may manage reviewer assignments.
  - **Eligible teams:** Select teams whose members may manage reviewer assignments.

**Assignment permissions:** When assigning or unassigning reviewers, the following rules apply in order:

1. **Allow self-assignment:** When disabled, users cannot assign or unassign themselves.
2. **Excluded assigners:** Excluded users and members of excluded groups or teams cannot assign or unassign reviewers.
3. **Eligible assigners:** When configured, only eligible users and members of eligible groups or teams can assign or unassign reviewers. If no users, groups, or teams are selected, no additional restrictions apply.
4. **Page permissions:** Users must have permission to edit the page, and **Manually assign reviewers** must be enabled.

- **Excluded assigners:** Select users, groups, and teams whose members cannot assign or unassign reviewers.

  - **Excluded users:** Select users who cannot manage reviewer assignments.
  - **Excluded groups:** Select groups whose members cannot assign or unassign reviewers.
  - **Excluded teams:** Select teams whose members cannot assign or unassign reviewers.

If no users, groups, or teams are selected, no assigners are excluded.

![Assigner configuration showing eligible and excluded assigner settings.](/cms_trial/assets/9eb21988-d8fb-4702-a208-f98cd822cf42.png)

If you do not have permission to assign or unassign reviewers, the **Assign** button remains visible but is disabled in the workflow state dialog.

### 5. Due date and reminders

Set an optional deadline for each approval and choose whether to send daily email reminders to pending reviewers.

![image-20261209-100927.png](/cms_trial/assets/eaaefbe4-9437-4cd0-9c4b-2131d75bc586.png)

**Approval due date:** Choose one of the following options:

- **No due date:** The approval doesn't have a deadline. This is the default option.

![image-20261215-085822.png](/cms_trial/assets/25c99ab5-c270-48ad-a67f-0681b9c61ead.png)

- **Custom due date:** Set a deadline for the approval

  - Choose a due date format:

    - **Period:** Enter a value and select a duration unit: **Year(s)**, **Month(s)**, **Week(s)**, **Day(s)**, **Hour(s)**, **Minute(s)**, or **Second(s)**.
    - **Fixed Date:** Pick a date from the calendar.
    - **ISO\_8601:** Enter a formatted duration string.
    - **Value Reference:** Enter a reference to another value.

![image-20261215-085625.png](/cms_trial/assets/f288e947-5fa7-43de-9d2f-4dc0eb5bb91d.png)

Each approval has its own due date, independent of the workflow state's expiration date. You can set different deadlines for multiple approvals within the same state.

When an approval has a due date and is still open, anyone who can view the content and open the workflow state dialog can see the approval due date and time remaining. The due date indicator and optional email reminders help keep reviews moving and prevent approvals from remaining pending unnecessarily.

Reaching the due date doesn't automatically approve or reject the content or change its workflow state. Reviewers can still approve or reject the content after the deadline.

- **Send daily email reminders:** Select this checkbox to send daily email reminders to pending reviewers. This setting is disabled by default.

When enabled, daily email reminders start three days before the approval due date. Pending reviewers receive at most one reminder per approval per day, up to and including the due date.

Reminders stop for an individual reviewer when they approve or reject the content, or when they are unassigned or excluded from the approval. Reminders stop for all remaining reviewers when the approval decision is reached according to the configured decision criteria, even if some reviewers haven't submitted their decisions.

For example, if an approval requires at least three reviewers to participate, reminders stop for everyone once three reviewers have submitted their decisions and the approval outcome is finalized. Other assigned reviewers don't receive further reminders.

#### Reminder emails

When daily email reminders are enabled, pending reviewers receive a standard *Review reminder* email.

The email includes:

- The document title and a link to the page or blog post.
- The approval name.
- The approval due date and time remaining.
- A **Review document** link to open the content.

The email asks reviewers to approve or reject the content before the due date and explains that daily reminders continue until they submit their decisions.

Changes to an approval's due date or reminder settings don't affect an approval that is already in progress. The updated settings apply when the content starts a new approval cycle.

Once all the above settings are configured, click **Add** in the *Add approval* dialog. The new approval has now been added to your workflow.

![image-20261209-113312.png](/cms_trial/assets/c2ee36d9-ba0d-47cb-8880-b60e4cca9b63.png)

**Related topics**

- [E-signatures (credentials)](/cms_trial/space/CDMC/2192903044/E-signatures+(credentials)/)