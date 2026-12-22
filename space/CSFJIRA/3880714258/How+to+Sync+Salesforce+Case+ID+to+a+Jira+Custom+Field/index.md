# How to Sync Salesforce Case ID to a Jira Custom Field

## Summary

This article explains how to capture the Salesforce **Case ID** (or any other Salesforce field) and automatically populate it into a Jira custom field after creating a Salesforce record from a Jira issue. This is achieved by configuring field mappings and utilizing the "Pull" functionality within the **Connector for Salesforce & Jira**.

## Environment

- **Product:** Connector for Salesforce & Jira
- **Platform:** Jira Cloud

## Use Case

A user successfully creates a Salesforce Case from a Jira issue using the connector. They want the generated Salesforce **Case ID** to be automatically stored in a specific Jira custom field for tracking or reporting purposes.

## Solution

To sync the Salesforce Case ID to Jira, follow these two main steps:

### 1. Configure Field Mapping

First, you must establish a mapping between the Salesforce field and the Jira field.

1. In Jira, navigate to your project's **Connector Binding** settings.
2. Go to **Entity & Field Mappings**.
3. Locate the mapping for the **Case** object.
4. Add a new field mapping:

   - **Salesforce Field:** `Case ID` (or `Id`)
   - **Jira Field:** Select your desired Jira custom field (e.g., a text field named "SF Case ID").
   - **Direction:** Ensure the mapping allows syncing from Salesforce to Jira (Pull).
5. Save the configuration.

For detailed steps on mapping, refer to the [official documentation on configuring entity, field, and value mappings](https://support.appfire.com/space/CSFJIRA/1854180614/Configure+entity,+field,+and+value+mappings).

### 2. Populate the Field in Jira

Once the mapping is configured, you can populate the Jira field using one of the following methods:

#### Method A: Automatic Pull upon Creation

When creating a new Salesforce record from the Jira issue:

1. Click **Create Salesforce Object** in the Salesforce panel.
2. In the **Create Salesforce record** dialog, look for the **After creating** dropdown.
3. Select **Pull from Salesforce**.
4. Click **Create**.

   - *Result:* Jira will immediately pull the field values (including the new Case ID) from Salesforce into the mapped Jira field.

#### Method B: Manual Pull

If the record is already created or the automatic pull was not selected:

1. Open the Jira issue.
2. In the **Connector for Salesforce** panel, locate the associated Case.
3. Click the **Pull** button.

   - *Result:* This manually triggers a synchronization that updates the Jira fields based on the current Salesforce data.

---

**Related Articles:**

- [Configure entity, field, and value mappings](https://support.appfire.com/space/CSFJIRA/1854180614/Configure+entity,+field,+and+value+mappings)