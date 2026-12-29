# How to sync the Salesforce Case ID to a Jira custom field

## Summary

This article explains how to capture the Salesforce **Case ID** (or any other Salesforce field) and automatically populate it into a Jira custom field after you create a Salesforce record from a Jira issue. To do this, you configure field mappings and use the **Pull** functionality in **Connector for Salesforce & Jira**.

## Environment

- **Product:** Connector for Salesforce & Jira
- **Platform:** Jira Cloud

## Use case

You create a Salesforce case from a Jira issue using the connector. You want the generated Salesforce **Case ID** to be stored automatically in a specific Jira custom field for tracking or reporting.

## Solution

To sync the Salesforce Case ID to Jira, configure a field mapping and then populate the field in Jira.

## Configure the field mapping

First, map the Salesforce field to the Jira field.

1. In Jira, go to your project's **Connector Binding** settings.
2. Go to **Entity & Field Mappings**.
3. Locate the mapping for the **Case** object.
4. Add a new field mapping:

   - **Salesforce field:** `Case ID` (or `Id`)
   - **Jira field:** Select your Jira custom field (for example, a text field named **SF Case ID**).
   - **Direction:** Make sure the mapping allows syncing from Salesforce to Jira (Pull).
5. Save the configuration.

For detailed mapping steps, see the [official documentation on configuring entity, field, and value mappings](https://support.appfire.com/space/CSFJIRA/1854180614/Configure+entity,+field,+and+value+mappings).

## Populate the field in Jira

After you configure the mapping, populate the Jira field using one of the following methods.

### Method A: Automatic pull on creation

When you create a new Salesforce record from the Jira issue:

1. Click **Create Salesforce Object** in the Salesforce panel.
2. In the *Create Salesforce record* dialog, find the **After creating** drop-down.
3. Select **Pull from Salesforce**.
4. Click **Create**.

   - *Result:* Jira immediately pulls the field values (including the new Case ID) from Salesforce into the mapped Jira field.

### Method B: Manual pull

If the record already exists or you didn't select the automatic pull:

1. Open the Jira issue.
2. In the **Connector for Salesforce** panel, locate the associated case.
3. Click **Pull**.

   - *Result:* This manually triggers a synchronization that updates the Jira fields based on the current Salesforce data.

## Related articles

- [Configure entity, field, and value mappings](https://support.appfire.com/space/CSFJIRA/1854180614/Configure+entity,+field,+and+value+mappings)