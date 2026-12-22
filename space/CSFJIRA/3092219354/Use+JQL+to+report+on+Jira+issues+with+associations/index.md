# Use JQL to report on Jira issues with associations

Associations made with Salesforce from Jira are recorded in the issue's fields. This guide explains how those fields can be viewed and used as [Jira Query Language (JQL)](https://support.atlassian.com/jira-software-cloud/docs/what-is-advanced-searching-in-jira-cloud/) filters for reporting purposes.

This feature uses the following Jira fields when the application is installed:

- Associations - displays a list of associated Salesforce records.
- Association Count - displays the amount of associated Salesforce records.

For the application to be able to populate and update the **Associations**and **Associations Count** fields, they should be added to the *Edit Issue* Screen. An administrator is required to configure the fields in the project settings.

- If the fields are not added to the **Edit Issue Screen**, they cannot be updated.
- If the fields are added to the **View Issue Screen**, they are editable and can be edited manually. We recommend removing these fields from the *View Issue* screen and avoiding updating them manually.
- If the fields are updated manually, the application will sync them again when the next association-related action occurs.

For more information regarding screen configuration, refer to [Configure the issue detail view](https://support.atlassian.com/jira-software-cloud/docs/configure-the-issue-detail-view/).

You can use these fields to search Jira issues through the issue navigator. For example, to search for issues associated with a specific Salesforce record or issues with a specific number of associations.

## Version differences

### Jira Cloud

By default, the fields are empty; they will be populated on the following association-related actions (eg, issue being associated).

| **Jira** | **Salesforce** |
| --- | --- |
| A Salesforce record is created for the issue. | A Jira issue is created for the record. |
| A Salesforce record is associated with the issue. | A Jira issue is associated with the record. |
| The issue is unassociated (unlinked) from a Salesforce record. | The record is unassociated (unlinked) from a Jira issue. |
| A Salesforce record is created (and associated with the issue) through workflow post-function. |  |

### Jira Data Center

- If the **Associations** and **Associations Count** custom fields are not created, disable and enable the app.
- Configure the field configuration and update renderers for **Associations** field to Wiki Style Renderer to avoid the field context looking broken.

By default the fields are empty, but they will be populated when the Jira Issue is updated and if there is an association for the issue.

| **Jira** | **Salesforce** |
| --- | --- |
| A Jira issue is updated. |  |

## Creating an association

1. Open a Jira issue from a project that is bound with Salesforce. You can see the **Associations**and **Associations Count**fields are empty.

   Image — asset pipeline pending  
   Jira issue detail showing empty Associations and Associations Count fields in Connector for Salesforce and Jira (Cloud).
2. If they are already populated, go to the next step. Otherwise, to populate those fields, check out [Configuring an association](/cms_trial/space/CSFJIRA/3091956652/Configure+an+association/) on how to create an association between Jira issues and Salesforce.

   Image — asset pipeline pending  
   Jira issue detail with populated Associations and Associations Count fields in Connector for Salesforce and Jira (Cloud).

If the association has been created before this feature was implemented, the Associations and Association Count fields will still be empty despite having an association. You will have to [Create a Salesforce record from Jira](/cms_trial/space/CSFJIRA/3091465546/Create+a+Salesforce+record+from+Jira/) or [Configure a new association with a Salesforce](/cms_trial/space/CSFJIRA/3091956652/Configure+an+association/) record.

We recommend unlinking the existing association and linking it back again to trigger the update for the *Associations* and *Association Count* fields.

## Use JQL to filter association fields

1. In Jira, select **Filters** > select **Advanced issue search**.
2. Next, select **More**> check **Associations** and **Association Count** options. Filter the other fields relevant to your report.

   Image — asset pipeline pending  
   Jira filter options menu with Associations and Association Count checkboxes selected in Connector for Salesforce and Jira.
3. Search for work item associated with a Salesforce record with a specific Object ID.

   Image — asset pipeline pending  
   JQL query searching for Jira work items associated with a specific Salesforce Object ID in Connector for Salesforce and.
4. Search for work items with specific counts of association.

   Image — asset pipeline pending  
   JQL query filtering Jira work items by specific association count in Connector for Salesforce and Jira (Cloud).

## Related information

- [Create a Salesforce record from Jira](/cms_trial/space/CSFJIRA/3091465546/Create+a+Salesforce+record+from+Jira/)
- [Configure an association](/cms_trial/space/CSFJIRA/3091956652/Configure+an+association/)