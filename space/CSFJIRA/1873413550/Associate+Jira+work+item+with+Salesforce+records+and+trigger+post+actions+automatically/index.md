# Associate Jira work item with Salesforce records and trigger post actions automatically

## Overview

Salesforce Apex API methods allow for associating a Jira work item with a Salesforce record or a list of Salesforce records and triggering a default action that happens immediately after an association. This simplifies the process of integrating Salesforce with Jira by eliminating the need for custom API code.

- `associateJiraIssue`- associates a Jira work item with a list of Salesforce records, for example, cases, accounts, or contacts. It doesn’t trigger default post-actions after the association.

  - Syntax**:** `associateJiraIssue(String jiraKey, List<SObject> sObjects)`
  - Parameters**:**

    - `jiraKey`: The Jira work item key
    - `sObject`: A type of Salesforce object for the records you want to associate with the specified Jira work item. To learn more about `sObject`, see the [Salesfors developers](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_sobject.htm) documentation.
- `associateJiraIssueWithDefaultPostActions` - associates a Jira work item with a list of Salesforce records and triggers default post-action. Administrators can configure the default action that happens immediately after an association in the **Connections** settings.
- Image — asset pipeline pending  
  Result display after associating Jira issue with Salesforce records using Connector for Salesforce and Jira (Cloud).
- Syntax**:** `associateJiraIssueWithDefaultPostActions(String jiraKey, List<SObject> sObjects)`

  - Parameters**:**

    - `jiraKey`: The key of the Jira work item.
    - `sObject`: A type of Salesforce object for the records you want to associate with the Jira work item. To learn more about `sObject`, see the [Salesforse developers](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_sobject.htm) documentation.

These methods eliminate the need for complex custom code when interacting with Jira endpoints to update associations.

## Before you start

- Ensure that the Jira work item key provided is valid and accessible using the connected Jira instance ([set up a connection to Salesforce](/cms_trial/space/CSFJIRA/1873379599/Set+up+a+connection+to+Salesforce+(Jira+Cloud)/), [bind a project to a connection](/cms_trial/space/CSFJIRA/1873379785/Bind+a+space+to+a+connection+(Jira+Cloud)/)).
- Configure the default post-actions triggered by `associateJiraIssueWithDefaultPostActions` in the **Connections** setup in the Jira-Salesforce integration. [Configure connection settings after Associating](/cms_trial/space/CSFJIRA/1853653945/Configure+connection+settings/).

## Instructions

1. In Salesforce, in the upper right corner, click the gear icon (▢) and select **Setup**.
2. In the **Quick Find** box, type `Apex Triggers`.
3. Click **Developer Console** on the *Apex Triggers*screen.

   Image — asset pipeline pending  
   Developer Console screen showing Apex Triggers in Salesforce.
4. On the *Developer Console*screen, select **File** > **New** > **Apex Trigger**.

   Image — asset pipeline pending  
   New Apex Trigger dialog with File menu open in Developer Console.
5. Fill in Apex Trigger details:  
   For example:  
   **Name:** `AssociateOnCreate`  
   **sObject:** Case - Select the Salesforce Object type you want to associate from the list.

   Image — asset pipeline pending  
   Apex Trigger details form with Name and Object fields filled in.
6. Click **Submit**.
7. Paste the Apex Trigger into the code console.

   Image — asset pipeline pending  
   Apex Trigger code example for Connector for Salesforce and Jira (Cloud) integration.

### Example Apex Trigger

Here is an example of using `associateJiraIssueWithDefaultPostActions` in an Apex trigger to associate a Jira work item with newly created Salesforce cases:

```text
trigger AssociateOnCreate on Case (after insert) {
    JCFS.API.associateJiraIssueWithDefaultPostActions('S8U-8', Trigger.new);
}
```