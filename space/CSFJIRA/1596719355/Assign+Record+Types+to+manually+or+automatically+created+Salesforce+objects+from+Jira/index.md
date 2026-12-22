# Assign Record Types to manually or automatically created Salesforce objects from Jira

## Purpose

Salesforce users have multiple record types for their objects and want to assign a specific record type to a Salesforce object when creating a new record, whether manually or automatically.

This article helps you understand how to select the record type during the creation process.

## Answer

1. In Jira, click **Settings** (▢)> **Work items** > under **Fields**, click **Fields.**

   Image — asset pipeline pending  
   Fields view
2. Click **Create new field**.
3. Search and select “**Select List (Single choice)**” custom field (for example **Record Type**).
4. In the **Options** field, add all the record types that the connector will use.
5. Click **Create**.
6. Then, map the custom field with the relevant project screens and click **Update**.
7. Search for the field you have created and click **Contexts and default value**.   
   Edit the default value or options necessary.

   Image — asset pipeline pending  
   Salesforce field editor showing Record Type options and default values.
8. Map the **Record Type** Jira field with the **Record Type ID** Salesforce field. 

   Image — asset pipeline pending  
   Connector for Salesforce and Jira mapping between Record Type Jira and Salesforce ID fields.
9. In Salesforce, go to **Setup** > **Object Manager** > **Case** > **Record types** and click the **Record type** name. The ID of that Record type can be taken from the URL:

   Image — asset pipeline pending  
   Salesforce URL bar showing Record Type ID in the address.
10. Map the options of the **Record Type** field with the ID of the Case Record Types and click **Save**.

    Image — asset pipeline pending  
    Connector for Salesforce and Jira mapping configuration linking Record Type options to Case Record Type IDs.
11. Now, by manually or automatically creating a Salesforce Record from the association tab in Jira issues, the Record type will be assigned to the created Salesforce Objects from Jira.