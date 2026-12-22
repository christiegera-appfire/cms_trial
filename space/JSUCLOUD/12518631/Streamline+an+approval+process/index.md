# Streamline an approval process

---

|  |  |
| --- | --- |
| **Goal** | Save time and effort by streamlining approvals processes |
| **Scenario** | You want to eliminate unnecessary steps and downtime for those requesting approval, and those approving too. Use automation to automatically transition issues that don’t need approval and restrict the Approved action to selected users. |
| **JSU Components** | - [Follow Up Transition](/cms_trial/space/JSUCLOUD/12518817/Follow+Up+Transition+post+function/) post function - Value Field condition (Jira) - [User is in any users](/cms_trial/space/JSUCLOUD/12518827/User+Is+In+Any+Users+condition/) condition (JSU) |

## How to configure this rule

In this example, we are using an Approvals workflow that we configured for this use case. You can [re-create this workflow](https://support.atlassian.com/jira-cloud-administration/docs/work-with-issue-workflows/) in your instance in a few minutes. The main feature of the workflow is that from the submit status, the issue can move to either awaiting approval or approved.

Image — asset pipeline pending  
Approval workflow in Jira

First, we want to set the criteria we'll use for determining what *requires approval*and what can be streamlined to be automatically *approved***.**

### Part 1: Add Value Field conditions for the Submit → Awaiting Approval transition

1. Create a draft of your project workflow. If you're unsure how to get to this page, follow the onboarding steps in [Edit a Jira Workflow](https://appfire.atlassian.net/wiki/spaces/JSUCLOUD/pages/12519274). You can then view your workflow in Text or Diagram mode. The steps in this use case represent Diagram mode. If you haven't already, switch the workflow viewer to Diagram mode.
2. Select the transition (arrow) connecting the  SUBMIT and AWAITING APPROVAL statuses to display the transition rule options menu.
3. Select **Conditions** from the options list to display the *Conditions* tab.

   Image — asset pipeline pending  
   Draft Jira workflow in diagram view with the transition options menu displayed.
4. Select **Add Condition**.

   Image — asset pipeline pending  
   Conditions tab on the draft workflow transition page.
5. Select the *Value Field* condition, then select **Add** at the bottom of the page.

   Image — asset pipeline pending  
   List of available workflow conditions in Jira with the Value Field condition selected.
6. Now, let's configure the condition to ensure that only the desired issues can transition to awaiting approval.

   1. **Field**: Select the field you want to inspect to determine if an approval can be streamlined for it. In our case, we have a field called `'Budget Required' that we've selected`.
   2. **Condition** - Choose the type of comparison you will use when comparing with the value. In our case, we want to require approval when the *Budget Required* is greater than (or equal to) 1,000. So we need to choose `greater-than-or-equal-to / >=`***.***
   3. **Value**: Type in the value you want to compare the field against. In our example, our chosen value is `1,000`***.***
   4. **Comparison Type**: To ensure that the value (a number) can be compared against the field (also a number), we need to specify that, in this scenario, the value is a `Number`***.***

      Image — asset pipeline pending  
      Value Field condition configuration for budget greater than or equal to 1000.
7. Select **Add**. A preview of the condition we've just configured displays.

   Image — asset pipeline pending  
   Draft Jira workflow summary page for the Awaiting Approval transition.
8. Publish the draft workflow. Now let’s configure a rule for the other transition.
9. Return to the Approvals workflow and create a draft again.
10. Select the transition (arrow) connecting the submit and approved statuses to display the transition rule Options menu.
11. Repeat steps 3-7, only in the case, we set the Conditionfieldto less-than`<`to ensure that issues with a Budget Required of less than 1,000 can be moved to Approved instead of awaiting approval.

    Image — asset pipeline pending  
    Value Field condition configuration for budget less than 1000.
12. Select **Add**. A preview of the condition we've just configured displays as with the previous condition.
13. Publish the draft workflow then move to Part 2.

### Part 2: Add the User is in any user condition for the Awaiting Approval → Approved transition

1. In the draft workflow, select the transition (arrow) connecting the  AWAITING APPROVAL  and approved statuses to display the transition rule options menu.
2. Select **Conditions** from the options list to display the *Conditions* tab.
3. Select **Add Condition**.
4. Select the *User is in Any Users* condition then select **Add** at the bottom of the page.
5. Add one or more users to the condition. Only the selected users can transition the issue.

   Image — asset pipeline pending  
   JSU-add-condition-approvals.png
6. Select **Add**.

### Part 3: Add JSU’s Followup Transition post function

1. Create another draft of the Approvals workflow.
2. In Diagram mode, select the transition (arrow) connecting In progress and submit.
3. Select **Post Functions**from the Options menu.

   Image — asset pipeline pending  
   Draft Jira workflow in diagram view with the transition options menu displayed.
4. Select **Add post function** on the *Post Functions* tab.
5. Select *Follow Up Transition (JSU)* then select **Add** at the bottom of the page.

   Image — asset pipeline pending  
   List of available Jira workflow post functions with the Follow Up Transition selected.
6. You do not need to configure the post function. Select **Add** again.

   Image — asset pipeline pending  
   Follow Up Transition post function configuration page.
7. Publish the workflow.

### Test the rule and see the automation in action

1. Go to an open issue in your Approvals project. In our case, we have an issue currently in  In progress and with a *Budget Required*of 500.

   Image — asset pipeline pending  
   Example Jira issue with a budget field set to 500.
2. Let's move the status to submit.

   Image — asset pipeline pending  
   Example Jira issue with a budget field set to 500 moved to Submit status.
3. The issue moves to the submit status, then a second (or two) later, automatically to the approved status.

   Image — asset pipeline pending  
   Example Jira issue with a budget field set to 500 moved to the Approved status.

   The issue history confirms this streamlined transition occurred.

   Image — asset pipeline pending  
   History tab in example Jira issue shows the issue was moved from Submit to Approved.
4. Now try the same scenario, but where the *Budget Required* is 1,000, or more.

   Image — asset pipeline pending  
   Example Jira issue with a budget field set to 1000.
5. Let's move this issue to submit just like we did before.

   Image — asset pipeline pending  
   Example Jira issue with a budget field set to 1000 moved to Submit status.
6. Again, the issue is forwarded to its appropriate next transition; in this case, as the *Budget Required* valueis greater-than-or-equal-to 1,000, it's moved to awaiting approval. Only the users named in the User is in Any User condition set up in Part 2 can select the Approved transition.

   Image — asset pipeline pending  
   Example Jira issue with a budget field set to 1000 moved to the Awaiting Approval status.
7. The issue history confirms that JSU helped us streamline the approvals here.

   Image — asset pipeline pending  
   History tab in example Jira issue shows the issue was moved from Submit to Awaiting Approval.