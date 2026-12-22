# How to sync the Jira "Flagged" status into Salesforce using the Connector for Salesforce & Jira

## Problem

Users want to automatically reflect the **Flagged** status of a Jira work item (such as a Task, Story, Bug, or Epic) into a field in Salesforce. However, even though the work item is marked as **Flagged** in Jira, the corresponding field in Salesforce remains **empty** or does not display the expected value.

## Solution

To sync the **Flagged** status into Salesforce, follow this approach:

1. Understand the **Flagged** fieldbehavior in Jira.

   - If a Jira work item is flagged, the value of the **Flagged** field is set to **"Impediment**.”
   - If the Jira work item is **not flagged**, the field remains **empty**.
2. Create a new **Text** field in Jira.

   1. In Jira, go to **Settings** > **Work Items** > **Fields**.
   2. Create a **Text Field** (e.g., `Jira Flagged Status`).
   3. Add this custom field to the **Create** and **Edit** screens for the relevant work types.
   4. Optionally, include it in the **View** screen.
3. Map the **Custom Field** in Connector for Jira & Salesforce.

   1. Go to **Jira** > **Apps** > **Connector for Salesforce** > **Bindings** > **Mappings**.
   2. Map the custom Jira text field (for example, `Jira Flagged Status`) to the appropriate **Salesforce field** (for example, a text or boolean field).  
      Example mapping:

      Image — asset pipeline pending  
      Example field mapping between Jira Flagged Status and Salesforce text field.
4. Configure **Value mapping** forthe **Flagged** field**.**

   1. Navigate to the **Field Mapping Configuration**.
   2. Map the values as follows:  
      `yes` value in Jira mapped to `true` value in Salesforce  
      `no` value in Jira mapped to `false` value in Salesforce  
      This ensures that flagged work items in Jira are represented accurately in Salesforce.  
      Example mapping:

      Image — asset pipeline pending  
      values configuration for field mapping
5. Automate the **Flagged** field updatein Jira.

   To ensure the custom field in Jira is updated when a work item is flagged:

   1. Go to **Jira** > **Settings** > **System** > **Global Automation** > **Create Rule**.
   2. Click **Create from scratch**.
   3. Configure a rule as follows:

      - **Trigger**: Field value changed → **Flagged**.

        Image — asset pipeline pending  
        Field value changed
      - Add **Condition**:   
        IF Flagged = **"Impediment"**, update the custom text field with **"Yes"**.

        Image — asset pipeline pending  
        If block example
      - **THEN Add an action**: **Edit work item** → Select the Jira custom field and set the value to “yes”

        Image — asset pipeline pending  
        Edit work item with the value set to yes
      - **Condition**: click **Add else** > **Add condition** > **Work item fields condition** and set it:

        - **Field**: **Flagged**
        - **Condition**: **is empty**

          Image — asset pipeline pending  
          Condition rule set to is empty for syncing Jira Flagged status.
      - **THEN: Add an action**: **Edit work item**: Select the Jira custom field and set the value to “no”

        Image — asset pipeline pending  
        Edit work item example

Here is an overview of the Automation:

Image — asset pipeline pending  
Automation overview

**Result**:

1. When flagging a Jira issue, the **custom text field** is updated to **"yes**." If not, the value will be **“no”**
2. This triggers the **Auto-Push** to Salesforce, and the corresponding Salesforce field will display the value **"true" or “no”** depending on the Flagged field value.

- The **Auto-Push** feature must be enabled in the Jira-Salesforce connector so the changes can sync automatically.
- This solution provides a clear and automated method to reflect the **Flagged** status in Salesforce without manual intervention.