# Unable to search Jira issues in the Salesforce component

## Summary

Searching for Jira issues doesn't populate any results neither in the Salesforce Visualforce page nor in the Jira Issues component.

Image — asset pipeline pending  
Salesforce Visualforce page showing empty search results for Jira issues.

Image — asset pipeline pending  
Jira Issues component in Connector for Salesforce and Jira with no search results.

## Environment

- Jira Cloud

## Cause

The integration user has to have the **Browse Project** permission granted to **all** of the bound projects.

## Resolution

Ensure that all of the bound projects (**Jira icon > Salesforce > Bindings**) have been granted the **Browse Project** permission.