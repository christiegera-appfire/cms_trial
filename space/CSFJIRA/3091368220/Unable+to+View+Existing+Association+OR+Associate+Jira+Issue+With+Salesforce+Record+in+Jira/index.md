# Unable to View Existing Association OR Associate Jira Issue With Salesforce Record in Jira

## Summary

1. The Salesforce panel in a Jira ticket does not show the existing associations and the Salesforce record keeps on spinning. This could happen to account, opportunity, contact, etc.

   ![Salesforce panel in Jira ticket with loading spinner on associated record.](/cms_trial/assets/838a3470-ab24-4117-a61e-3573d121c97c.PNG)
2. When searching for a Salesforce record, no results are returned and an endless searching progress is observed.

   ![Salesforce record search dialog in Connector for Salesforce and Jira with no results returned.](/cms_trial/assets/4c291989-7257-4bbf-aa02-0b9f4e0b4c5f.PNG)
3. In the browser console, you will see error messages as below:

   ![Browser console displaying error messages from Connector for Salesforce and Jira.](/cms_trial/assets/f0013424-bf37-4d2b-a34e-6ebe1a317449.PNG)

## Environment

Not applicable.

## Diagnostics Steps

Not applicable.

## Cause

Salesforce object in the Connections' settings are configured with invalid fields. The invalid fields may exist due to permission or the field has been removed from Salesforce.

The examples of invalid fields are shown in Red text below.

![Invalid field examples highlighted in red in Connector configuration.](/cms_trial/assets/74c4a24f-89cc-4877-85e4-20b278ec4540.PNG)

## Workaround

Not applicable.

## Resolution

Remove the invalid fields from the Connection's settings.