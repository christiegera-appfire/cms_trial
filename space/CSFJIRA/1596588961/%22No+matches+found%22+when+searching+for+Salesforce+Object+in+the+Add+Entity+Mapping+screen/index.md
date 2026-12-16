# "No matches found" when searching for Salesforce Object in the Add Entity Mapping screen

## Summary

When adding an Entity Mapping in the *Bindings* page, the available Salesforce Objects are not shown in the dropdown and cannot be searched.

![Add Entity Mapping dialog showing empty dropdown with no Salesforce Objects available.](/cms_trial/assets/158f1e55-019e-435d-a95f-935d506a64e4.png)

## Environment

- JIRA Cloud

## Diagnostics Steps

Not applicable.

## Cause

There are no defined Salesforce Objects set up in the *Connection Configuration* page.

![Connection Configuration page showing no Salesforce Objects defined.](/cms_trial/assets/82c8156c-c0eb-480a-b37a-6799dee057cb.png)

## Workaround

Not applicable.

## Resolution

1. Go to **Apps** > **Salesforce** > **Connections** > **Configure**.
2. Click **Add Salesforce Objects** and add the required Salesforce Objects.
3. You can choose to toggle **Import Layout** on to automatically import fields from the Salesforce Object.

   ![Import Layout toggle option in Connector for Salesforce and Jira (Cloud) settings.](/cms_trial/assets/559713d6-380c-45cd-a827-4454fb29a66b.png)
4. Click **Next** and click **Apply Changes** on the top right of the page.