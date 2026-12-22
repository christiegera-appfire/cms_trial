# Configure Salesforce objects and fields in connection search results

This guide will help you configure Connection search results by setting up what **Salesforce Objects** are defined in the search as well as what **Salesforce Fields** are searchable. Only Salesforce object types and fields explicitly added here are available for entity and field mapping, enabling associations between Jira work items and Salesforce records. The objects and fields you configure will be visible to end users in Jira.

## Add Salesforce object types to the search results

1. Select **Apps** from the left sidebar in Jira.
2. Next to *Connector for Salesforce,* click **Menu** (▢) > **App settings**.
3. Under *Connector for Salesforce*, click **Connections**.
4. At the *Salesforce Connections*screen, click **Configure** next to the connection you want to set up.

   Image — asset pipeline pending  
   Configure Connection
5. Click **+Add Salesforce Object**.

   Image — asset pipeline pending  
   Add Salesforce Object button in Connector for Salesforce and Jira (Cloud).
6. At the *Add Salesforce Object* window, select a Salesforce object type you want to make available in Jira.

   Image — asset pipeline pending  
   Add Salesforce Object dialog to select object type.
7. Click **Next**.
8. Select the **Salesforce Field** you want to add and click **Add.**   
   Repeat for each field you want to include.

   Image — asset pipeline pending  
   Salesforce Field selection dropdown and Add button.

Fields added here will appear to end users in record views and mapping screens.

1. Click **Next.**  
   The *Connection Configuration* page opens with the list of Salesforce objects.
2. To save your configuration, click **Apply Changes**.

   Image — asset pipeline pending  
   Apply Changes button after adding Salesforce field.

   The Salesforce object types you just added now appear as a [searchable Salesforce Object in the Associate Object window](/cms_trial/space/CSFJIRA/3092284964/Associate+a+Salesforce+record+from+Jira/).

## Add a Salesforce field to an existing object

1. At the Salesforce *Connections* screen, click **Configure** next to the connection you want to modify.

   Image — asset pipeline pending  
   Salesforce Connections screen with Configure option.
2. At the*Connection Configuration* screen, click **Fields** next to the Salesforce object you want to configure.

   Image — asset pipeline pending  
   Connection Configuration screen with Fields option for Salesforce objects.
3. Select the Salesforce field you want to add from the **Salesforce Field** dropdown and click **Add**.

   Image — asset pipeline pending  
   Salesforce Field dropdown and Add button in configuration.
4. Click **Next**.
5. When the new **Salesforce Field** is added, click **Apply Changes**.

   Image — asset pipeline pending  
   Apply Changes button after adding Salesforce field.

## Render Object primary field instead of Object ID

We recommend configuring object details to display instead of object IDs in the Association details window in Jira. This makes Salesforce records easier to identify for end users — for example, showing the User object's Full Name field instead of an unreadable User object ID.

1. Add the Created By field to the Case object.

   Image — asset pipeline pending  
   Case object fields

   The Created By field is displayed as an ID in the *Association details* view:

   Image — asset pipeline pending  
   Association details view
2. Add the User Salesforce object and add the Full Name Salesforce Field as a primary field to replace the ID with meaningful data.

   Image — asset pipeline pending  
   User Salesforce object

   The Connector uses this configuration to automatically translate the object ID into the full name.

   Image — asset pipeline pending  
   Created by displayed as the full name

The primary field is automatically chosen to replace the object ID.

## Next steps

- [Bind a space to a connection](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=csfjira&title=Bind%20a%20Project%20to%20a%20Connection%20%28Jira%20Cloud%29&linkCreation=true&fromPageId=1873347420)