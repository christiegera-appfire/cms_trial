# Link to other Jira work items from Salesforce when creating a new Jira issue (NextGen)

This page explains how to link to a Jira issue when creating a new Jira work item from a Salesforce record.

By linking a Jira work item in Salesforce, you can communicate the linking information from the Salesforce record to a Jira issue, keeping the Jira team within the loop.

## Before you start

- Your administrator has completed a [project binding](/cms_trial/space/CSFJIRA/1873379785/Bind+a+space+to+a+connection+(Jira+Cloud)/) as well as [entity and field mappings](/cms_trial/space/CSFJIRA/1854180614/Configure+entity%2C+field%2C+and+value+mappings/) in Jira.
- Your administrator has configured [the Visualforce pages](/cms_trial/space/CSFJIRA/1873511459/Use+Jira+Issues+(NextGen)+with+Visualforce/) required for the Object.

## Linking a Jira Issue

1. In a Salesforce record, click **Associate/Create.**

   Image — asset pipeline pending  
   Associate - Create button in Salesforce record for linking Jira issues.
2. Click **Create Jira Issue,** and the issue creation window appears.

   Image — asset pipeline pending  
   Connector for Salesforce and Jira (Cloud) issue creation window with Associate or Create Jira Issue options.
3. Choose the desired **Jira Project** and **Issue Type**. All field and value mappings set by your administrator will be used to create the Jira issue.

   Image — asset pipeline pending  
   Create Jira issue dialog with Project, Issue Type, and field mappings displayed.
4. Click *More Fields to Review*to show the **Linked Issues** textboxes.

   Image — asset pipeline pending  
   Create Jira issue window with More Fields to Review section expanded showing Linked Issues textboxes.
5. In the *Linked Issues*column, choose the type of association for the linked issues and type into the search bar for the issue that you want to link with. The dropdown lists issues based on what you type, click on the relevant issue.

   Image — asset pipeline pending  
   Linked Issues dropdown showing association type selector and issue search results.
6. Once the *Linked Issues* section has been filled, click **Create**.

   Image — asset pipeline pending  
   Create Jira issue window with completed Linked Issues section and Create button ready.
7. Upon successful creation, the *Issue created successfully* and the *Issue linked successfully* messages appear.

   **Jira view**

   Image — asset pipeline pending  
   Jira issue view showing linked work items created from the Salesforce connection.

## Related information

- [Create an issue link](https://support.atlassian.com/jira-work-management/docs/link-an-issue/)
- [Configure an association](/cms_trial/space/CSFJIRA/3091956652/Configure+an+association/)
- [Associate a Jira Issue from Salesforce with Jira Issues (NextGen)](/cms_trial/space/CSFJIRA/3092284698/Associate+a+Jira+work+item+from+Salesforce+with+Jira+Issues+(NextGen)/)