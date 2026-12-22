# "This connection is not allowed to modify Salesforce data!" error when pushing data to Salesforce

## Summary

In Jira issue view, when clicking **Push**, an error message "This connection is not allowed to modify Salesforce data!" appears on the screen.

Image — asset pipeline pending  
Jira issue view showing error message 'This connection is not allowed to modify Salesforce data.'

## Environment

- JIRA Cloud
- JIRA Server
- JIRA Data Center

## Diagnostics Steps

Not applicable.

## Cause

The **Allow Modification** connection is configured as read-only, restricting the user from performing a manual push to Salesforce.

## Workaround

Not applicable.

## Resolution

1. Go to **Apps** > **Salesforce**> **Connections**.
2. Click **Configure** on the existing connection.
3. Scroll to the "Connection Settings" section.
4. Enable the **Allow Modification** toggle.

   Image — asset pipeline pending  
   Connector for Salesforce and Jira Allow Modification toggle in connection settings.

   ​​