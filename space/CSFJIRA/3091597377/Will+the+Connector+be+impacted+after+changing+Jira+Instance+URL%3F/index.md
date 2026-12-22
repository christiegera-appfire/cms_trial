# Will the Connector be impacted after changing Jira Instance URL?

## Purpose

Atlassian has recently released the Cloud Site Rename feature which allows changing the Jira instance URL.

More details are available in the following [documentation](https://support.atlassian.com/organization-administration/docs/update-a-product-url/), and Atlassian recommends [checking the apps from the top vendors in the Atlassian Marketplace](https://jira.atlassian.com/browse/CLOUD-10809) to find out if they're compatible with instance URL changes and if so, how that may affect your installed app.

## Answer

Per [this list](https://jira.atlassian.com/browse/CLOUD-10809), Connector for Salesforce & Jira is compatible with the Cloud Site Rename feature. Furthermore, as per our tests, changing the Jira instance URL does not have any impact on the connector, however, you will need to reauthorize the connection to ensure the connection between Jira and Salesforce continues to work.

Here's how to reauthorize the connection:

1. Log into your Jira.
2. In Jira > **Salesforce** > **Connections** > locate your connection > click **Revoke Access** then click **Revoke** to confirm.

   Image — asset pipeline pending  
   Jira Connections page showing Revoke Access button for a connection.
3. Click **Authorize**.

   Image — asset pipeline pending  
   Authorize button in Connector for Salesforce and Jira (Cloud) settings.
4. Select the environment type of your Salesforce instance, either **Production** or **Sandbox**.  
   Then click **Authorize** to authorize the connection.

   Image — asset pipeline pending  
   Connector for Salesforce and Jira dialog to select Production or Sandbox environment and authorize.

   If you're not logged into Salesforce, the browser will load a new page and prompt you to enter your Salesforce credentials.
5. If the authorization was successful, the **Status** will change to **Authorized**.

   Image — asset pipeline pending  
   Connector for Salesforce and Jira connection status displayed as Authorized.
6. After the connection is successfully authorized in Jira, [follow the steps in this page](https://appfire.atlassian.net/wiki/spaces/CSFJIRA/pages/470754678/Setting+up+a+connection+to+Jira) to update the API Access Token in Salesforce.