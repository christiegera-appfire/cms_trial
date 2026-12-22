# "No matches found" when searching for Salesforce Object in the Add Entity Mapping screen

## Summary

When adding an Entity Mapping in the *Bindings* page, the available Salesforce Objects are not shown in the dropdown and cannot be searched.

Image — asset pipeline pending  
Add Entity Mapping dialog showing empty dropdown with no Salesforce Objects available.

## Environment

- JIRA Cloud

## Diagnostics Steps

Not applicable.

## Cause

There are no defined Salesforce Objects set up in the *Connection Configuration* page.

Image — asset pipeline pending  
Connection Configuration page showing no Salesforce Objects defined.

## Workaround

Not applicable.

## Resolution

1. Go to **Apps** > **Salesforce** > **Connections** > **Configure**.
2. Click **Add Salesforce Objects** and add the required Salesforce Objects.
3. You can choose to toggle **Import Layout** on to automatically import fields from the Salesforce Object.

   Image — asset pipeline pending  
   Import Layout toggle option in Connector for Salesforce and Jira (Cloud) settings.
4. Click **Next** and click **Apply Changes** on the top right of the page.