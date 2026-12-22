# Mapping Account Name to a Jira Custom Field

## Purpose

If we map the Salesforce Account Field to a Jira Custom Field, it will be shown as the Account ID rather than its name like in the Salesforce. This behavior is expected due to the value inside the field being the ID rather than the name. An example is below:

Image — asset pipeline pending  
Jira custom field displaying Account ID value instead of Account name from Salesforce.

This article is to help the custom field showing the name of the Account rather than its ID, like the example shown below:

Image — asset pipeline pending  
Jira custom field displaying Account name value from Salesforce as the desired result.

## Answer

Rather than directly link the custom field to the Account, we can use the Salesforce Formula Field to get the Account Name first, then link it to the custom field.

The steps for the configuration are:

1. Navigate to **Salesforce Setup** > **Object Manager**.
2. Search for the linked Salesforce object and click to get its setup details.
3. Move to **Fields & Relationships** and click **New**.
4. Select **Formula** and click **Next**.
5. Label the field as you want and select **Text** as the **Formula Return Type**.

   Image — asset pipeline pending  
   Jira formula field configuration with Text selected as the Formula Return Type for the connector.
6. Insert "Account.Name" to the formula.

   Image — asset pipeline pending  
   Jira formula field editor with Account.Name inserted to map Salesforce account names.
7. Finish the field creation.

Check the Salesforce Record that the field able to get the Account Name then do a test pull from Jira to confirm that the Jira custom field is now showing the Account Name.