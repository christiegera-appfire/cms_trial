# "License update needed!" error message in Visualforce page and configuration page

## Summary

When accessing the JIRA Cloud for Salesforce configuration page or a Visualforce page in Salesforce, an error message appears saying "License update needed!"

Image — asset pipeline pending  
License update needed error in Connector for Salesforce and Jira configuration page.

## Environment

- JIRA Cloud
- Any version of Salesforce & JIRA Cloud Connector

## Cause

A new license or renewed license has been applied to the Salesforce & JIRA Cloud connector in JIRA, and the cache is not refreshing from the database.

## Workaround

Since the cache has not refreshed, you have to manually do so by disabling and re-enabling the Salesforce & JIRA Cloud Connectorwith the following steps:

1. Click the Settings (▢) icon **> Apps > Manage apps.**
2. Look for **Connector for Salesforce & Jira**.
3. Expand the section and click **Unsubscribe** and **Uninstall.**  
   Your data and license are safe but need to be revoked.

   Image — asset pipeline pending  
   Unsubscribe and Uninstall section for revoking app data and license.
4. Install the app again.

## Resolution

Not applicable.