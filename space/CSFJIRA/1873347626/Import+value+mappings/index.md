# Import value mappings

This page helps you understand how to value mappings from the CSV file imported from your local computer.

The following are the limitations of this feature:

- [Cascading field mapping](/cms_trial/space/CSFJIRA/1873413246/Configuring+Jira+cascading+fields+to+work+with+Salesforce+dependent+fields/) is not supported.
- File upload limitations:

  - Only CSV format files can be uploaded.
  - Maximum file size of 50kb.
  - Maximum of 200 rows per CSV file.
  - Minimum of 2 columns per CSV file.
- The Jira users imported from the CSV file are shown only as user IDs. The name of the user is not shown in the value mappings table.

  - Refer to [Export users from a site | Atlassian Support](https://support.atlassian.com/organization-administration/docs/export-users-from-a-site/) to get the list of users with the corresponding user ID.

## Guide

1. Select **Apps** from the left sidebar in Jira.
2. Next to *Connector for Salesforce,* click **Menu** (▢) > **App settings**.

   Image — asset pipeline pending  
   App settings menu option for Connector for Salesforce and Jira (Cloud).
3. Select your **Binding**, then click **Menu** (▢) > **Edit**.
4. Select the entity mapping.
5. In the *Field mappings* section, click **Menu** (▢) > **Configure** for a selected field mapping.

   Image — asset pipeline pending  
   Configure field mappings
6. Click **Import**.

   Image — asset pipeline pending  
   Import dialog for value mappings in Connector for Salesforce and Jira (Cloud).
7. In the **Upload file** phase, click **Upload a file** or drag and drop to upload the CSV file.

   Image — asset pipeline pending  
   Upload file phase with drag-and-drop area for CSV in value mapping import.

   The CSV file must be in format similar to the one shown.  
   *Jira Data* | *Salesforce Data*  
   *value 1* | *new value 1*  
   *value 2* | *new value 2*

   Image — asset pipeline pending  
   Example CSV format with Jira and Salesforce data columns.
8. Click **Next** when you see the *File uploaded successfully!* message.
9. Map the **CSV field** values to the existing **Value mapping field**, then click **Next**.

   Image — asset pipeline pending  
   Field mapping dialog for CSV columns to value mapping fields.
10. In the **Summary** phase, go through the uploaded field data and verify them. Once verified, click **Import**.

    Image — asset pipeline pending  
    Summary phase showing uploaded field data for verification before import.

    ℹ️ Toggling **Only show rows with problems** only shows you the fields uploaded that are flagged due to formatting issues or duplicate values.

When the value mapping import is successful, the *Entity Mapping updated successfully* message appears.