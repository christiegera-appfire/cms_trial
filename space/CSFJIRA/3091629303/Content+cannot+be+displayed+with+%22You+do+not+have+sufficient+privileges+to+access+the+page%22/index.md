# Content cannot be displayed with "You do not have sufficient privileges to access the page"

## Summary

When trying to access the Jira Visualforce page user sees the following error.

Image — asset pipeline pending  
Error message stating user lacks sufficient privileges to access the Jira Visualforce page.

This error message can appear even if the user profile has the Apex access class enabled, as mentioned in the following page - ["Create Jira Issues" and "Associate" Buttons are visible to admins only)](/cms_trial/space/CSFJIRA/2256275346/%22Create+Jira+Issues%22+and+%22Associate%22+buttons+are+visible+to+admins+only/).

## Environment

- Jira Cloud
- Jira DC

## Diagnostics Steps

Not applicable.

## Cause

This issue is usually related to users not having their profile enabled in the Security settings of the Visualforce Page as shown in the image below:

Image — asset pipeline pending  
Salesforce security settings for the Connector for Salesforce and Jira Visualforce page.

## Workaround

Not applicable.

## Resolution

This can be fixed in the Visualforce page security configuration. In Salesforce, go to **Setup >** (on the quick find box)  **Visualforce Page > 'Your\_VisualforcePage' > Security**as shown below:

Image — asset pipeline pending  
Salesforce Setup path to Visualforce Page security configuration for Connector for Salesforce and Jira.

Under **JiraIssuesCasePage**, add the profile of the users affected by this as shown below:

Image — asset pipeline pending  
Connector for Salesforce and Jira profile list under JiraIssuesCasePage security settings.