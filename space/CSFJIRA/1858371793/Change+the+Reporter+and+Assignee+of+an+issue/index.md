# Change the Reporter and Assignee of an issue

This page helps you configure the mappings to allow Connector for Salesforce to assign a different user to a created issue.

## Guide

1. Select **Apps** from the left sidebar in Jira.
2. Next to *Connector for Salesforce,* click **Menu** (▢) > **App settings**.

   Image — asset pipeline pending  
   App settings menu for Connector for Salesforce and Jira (Cloud).
3. Select your **Binding**, then click **Menu** (▢) > **Edit**.

   Image — asset pipeline pending  
   Binding edit screen accessed via Menu for Reporter and Assignee configuration.
4. On the *Entity mapping* screen, select the mappingyou want to configure.  
   For this example, let's select **Task** -> **Case** mapping.

   Image — asset pipeline pending  
   Entity mapping

The **Task → Case Field mappings** window opens on the right.

1. In the **Jira Field**, select **Reporter**, and in the **Salesforce Field**, select **Owner ID.**
2. Click**Add field mapping**.

   Image — asset pipeline pending  
   Field mapping
3. Next to the new field mapping**,** click **Menu** (▢) > **Configure**.

   Image — asset pipeline pending  
   Configure option
4. Select a **Jira** **default** and **Salesforce default** value for unmapped reporters and assignees.   
   For detailed instructions, see [Set default value](/cms_trial/space/CSFJIRA/1854180614/Configure+entity%2C+field%2C+and+value+mappings/).
5. Under the **Reporter** field, add the *username* of the account you want to add.

   Image — asset pipeline pending  
   Reporter field with username entry for Connector for Salesforce and Jira (Cloud).
6. For the **Salesforce Fields Value**, you are required to obtain an 18-character Owner ID.  
   To get this, write down your 15-character User ID from your Salesforce profile URL:

   Image — asset pipeline pending  
   Salesforce profile URL showing User ID for Owner ID conversion.
7. Use [this tool to make the conversion](https://www.adminbooster.com/tool/15to18) of the User ID.

   Image — asset pipeline pending  
   Tool interface to convert 15-character User ID to 18-character ID.
8. Copy the converted ID, paste it under the **Owner ID** column, click **+ Add**, then click **Configure**.

Make sure you paste or key in the Salesforce ID exactly as generated, with the correct case (this ID is case-sensitive). and with no spaces before or after the value. For example, `00590002fBnyAAE` is not the same as `00590002fbnyaae`.

Image — asset pipeline pending  
Example Salesforce ID format showing case-sensitive value with no spaces

1. In Salesforce, create a new case assigned to the designated owner, where the **Owner** in Salesforce is using the admin username that has already been mapped in Jira.
2. [Create a Jira Issue from Salesforce](/cms_trial/space/CSFJIRA/3091792703/Create+a+Jira+work+item+from+Salesforce/).

   Image — asset pipeline pending  
   Salesforce Case record details page
3. Back in Jira, you should now be able to see the admin user instead of "*Salesforce & Jira Cloud Connector*" as the **Reporter**.

   Image — asset pipeline pending  
   Jira issue showing admin user as Reporter instead of Connector for Salesforce and Jira (Cloud)
4. Go to Salesforce and change the *Case Owner* to change the case's owner to ensure the add-on can synchronize with the **Reporter** field.
5. Go back to Jira and **Pull** the updated changes made in Salesforce.  
   You should now be able to see the new changes.  
   The user must be manually mapped as well.