# Can't see the configure button in Installed Packages

## Summary

Certain users cannot see the **Configure** button under Installed Packages in Salesforce. This means they cannot access the connector's connection settings.

Image — asset pipeline pending  
Installed Packages list in Salesforce missing Configure button for Connector for Salesforce and Jira (Cloud).

## Diagnostics Steps

Not applicable.

## Cause

The user does not have this permission in Salesforce - "Download AppExchange Packages".

## Workaround

Not applicable.

## Resolution

In order to grant this permission:

1. In Salesforce go to **Setup** → **Users** → **Profiles.**

1. Search for “General User Permissions”and make sure there is a check on **Download AppExchange Packages**. It should look like this:

Image — asset pipeline pending  
General User Permissions settings with Download AppExchange Packages checkbox checked.

The user must have a **Salesforce license** to use this option.