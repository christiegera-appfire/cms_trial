# How to connect the Advanced Tables for Confluence app to the Jira application

## Overview

This guide outlines how to connect the **Advanced Tables for Confluence** app to **Jira** from the Atlassian Administration platform. Connecting these apps allows the **Advanced Table Viewer** macro to query and render Jira work item data directly within your Confluence pages.

**Permission boundaries**

- Jira data visibility in Confluence is strictly bound by Jira permissions.
- Advanced Tables adheres to Jira project and work item security-level permissions, ensuring that end users see only the Jira data they have permission to view.

## Prerequisites

- You must be an organization or site administrator for the target Atlassian site.
- Both Confluence Cloud and Jira Cloud (Software, Service Management, or Work Management) must be active on the same Atlassian site.
- Advanced Tables for Confluence must already be installed on your Confluence instance.
- You must have administrator access(or a Jira account with permission to authorize app connections) on the Jira site you want to connect to authorize the connection.

## Manage app connections

Follow these steps to establish the app connection between Advanced Tables for Confluence and your Jira instance. [Read more](https://support.atlassian.com/organization-administration/docs/managing-an-installed-app/#Manage-app-connections).

### **Navigate to Connected apps**

- Go to [admin.atlassian.com](https://admin.atlassian.com) and sign in.
- Select your **Organization** if you manage more than one.

  Image — asset pipeline pending  
  Select your organization to navigate to connected apps
- In the left navigation, select **Apps**, then choose **Sites**.
- Select your target site.

  Image — asset pipeline pending  
  Under Apps\_select target site.png
- In the left navigation, select **Connected apps**.
- The **Connected apps** page displays the list of apps currently installed in your instance.
- Find the Advanced Tables for Confluence app in the list of installed apps. You can use the quick search bar if needed.
- For the Advanced Tables for Confluence app, click **View app details**.

  Image — asset pipeline pending  
  In the Connected apps list, find Advanced Tables for Confluence and click View app details

### **App connections**

- On the app details page, click the **Connections** tab.

  Image — asset pipeline pending  
  from the Advanced Tables details page, click Connections tab
- The **App Connections** page displays a list of all Atlassian products (for example, Jira, Confluence) that this app can integrate with, along with their status (**Connected** or **Not connected**).
- To connect the **Jira** **app**, click **Connect** under **Actions**.

  Image — asset pipeline pending  
  Click Connect for Jira apps
- Review the permissions in the right panel detailing what data the app will access in Jira. Click **Connect** to grant permissions.

  Image — asset pipeline pending  
  Review permissions and click Connect
- The connection status for **Jira Apps** updates to **Connected**.

  Image — asset pipeline pending  
  Advanced Tables for Jira apps is connected to Jira Apps
- Once connected, users can now configure the Advanced Table Viewer macro to import data from the connected Jira site. Refer to [Configure Jira work items in Advanced Table Viewer macro](/cms_trial/space/TBL/3510927447/Configure+Jira+work+items+in+Advanced+Table+Viewer+macro/).

- Once the app connection is established, the link stays active until an administrator disconnects it or authorization is revoked in Jira.
- To disconnect the **Jira** **Apps** connection at any time, navigate to the **Connections** tab and click **Disconnect**.