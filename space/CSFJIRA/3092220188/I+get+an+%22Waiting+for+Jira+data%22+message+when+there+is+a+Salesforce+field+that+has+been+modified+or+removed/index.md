# I get an "Waiting for Jira data" message when there is a Salesforce field that has been modified or removed

## Summary

A "Waiting for Jira data" message keeps appearing when accessing a Jira work item or trying to pull data from Salesforce.

Sometimes, even the Salesforce panel in the Jira work item would not load.

Image — asset pipeline pending  
Waiting for Jira data loading state in Connector for Salesforce and Jira (Cloud) Salesforce panel.

Image — asset pipeline pending  
Waiting for Jira data message displayed in Connector for Salesforce and Jira (Cloud) panel.

​

## Environment

- Jira DC
- Jira Cloud

## Diagnostics steps

1. In Jira, under **Connector for Salesforce** app click **Connections**.
2. Click **Configure** next to your connection.
3. Click **Fields** for the object you are working with.

   Image — asset pipeline pending  
   Salesforce object Fields list in Connector for Salesforce and Jira (Cloud) diagnostic settings.
4. Check if one or more fields are highlighted in red.

   Image — asset pipeline pending  
   Salesforce fields with red highlighting indicating errors in Connector for Salesforce and Jira (Cloud).
5. Alternatively, click **Bindings**> **Mapping** for a selected project.
6. Click **Mappings** for selected entities to check if one or more fields are highlighted in red.

   Image — asset pipeline pending  
   Mappings dialog showing fields highlighted in red to identify missing or modified Salesforce fields.

## Cause

Some Salesforce fields might have been modified or removed.

## Workaround

Not applicable.

## Resolution

You need to remove the fields and mappings with the highlighted fields that are no longer available in Salesforce.