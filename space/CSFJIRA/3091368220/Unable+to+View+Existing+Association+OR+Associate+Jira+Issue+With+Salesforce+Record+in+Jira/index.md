# Unable to View Existing Association OR Associate Jira Issue With Salesforce Record in Jira

## Summary

1. The Salesforce panel in a Jira ticket does not show the existing associations and the Salesforce record keeps on spinning. This could happen to account, opportunity, contact, etc.

   Image — asset pipeline pending  
   Salesforce panel in Jira ticket with loading spinner on associated record.
2. When searching for a Salesforce record, no results are returned and an endless searching progress is observed.

   Image — asset pipeline pending  
   Salesforce record search dialog in Connector for Salesforce and Jira with no results returned.
3. In the browser console, you will see error messages as below:

   Image — asset pipeline pending  
   Browser console displaying error messages from Connector for Salesforce and Jira.

## Environment

Not applicable.

## Diagnostics Steps

Not applicable.

## Cause

Salesforce object in the Connections' settings are configured with invalid fields. The invalid fields may exist due to permission or the field has been removed from Salesforce.

The examples of invalid fields are shown in Red text below.

Image — asset pipeline pending  
Invalid field examples highlighted in red in Connector configuration.

## Workaround

Not applicable.

## Resolution

Remove the invalid fields from the Connection's settings.