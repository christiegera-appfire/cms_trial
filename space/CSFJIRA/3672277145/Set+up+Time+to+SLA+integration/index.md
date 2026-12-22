# Set up Time to SLA integration

This guide walks Jira admins through connecting Time to SLA to Connector for Salesforce & Jira, creating integrations that route specific Salesforce instances to a Time to SLA scope, and displaying Jira work item SLAs on Salesforce record pages.

An integration assigns a Time to SLA scope to one or more Salesforce instances connected through the connector. You connect Time to SLA once per tenant, and then create named integrations, each mapped to the Salesforce instance URLs it applies to. After you add the SLA component to a Salesforce record page, users can see the SLAs for an associated Jira work item directly on the record.

## Before you start

Make sure you have:

- Jira administrator access on the Jira instance with Connector for Salesforce & Jira.
- Salesforce administrator access to edit record pages
- [Set up a connection to Salesforce in Jira.](/cms_trial/space/CSFJIRA/1873379599/Set+up+a+connection+to+Salesforce+(Jira+Cloud)/)
- [Set up a connection to Jira in Salesforce](/cms_trial/space/CSFJIRA/1873346949/Set+up+a+connection+to+Jira/).
- [Mapped entities](/cms_trial/space/CSFJIRA/3664152459/Configure+entity+and+field+mappings+from+templates/) that should sync the SLA data (for example, Task Jira work item type with the Case Salesforce object type). Only mapped entities allow for associations and data synchronization.
- [Installed the Time to SLA app.](https://appfire.atlassian.net/wiki/spaces/TTSC/pages/35684371)
- [Defined SLAs in Time to SLA.](https://appfire.atlassian.net/wiki/spaces/TTSC/pages/35651691)

## Connect your Time to SLA token

Open Time to SLA and Connector in two browser tabs so you can copy and paste easily.

### **Part 1: Copy the token from Time to SLA**

1. In Time to SLA, go to **Administration** > **SLAs in Salesforce**.
2. Click **+ Token**.

   Image — asset pipeline pending  
   Time to SLA add Token
3. Click **Copy and close**. Store the API token to paste it in the next steps.

   Image — asset pipeline pending  
   new API token

### Part 2: Paste it into Connector

1. In Jira, select **Apps** from the left sidebar.
2. Next to *Connector for Salesforce and Jira,* click **Menu** (▢) > **App settings**.
3. Under *Connector for Salesforce and Jira*, click **Integrations**.
4. Click **Add Token**.

   Image — asset pipeline pending  
   Add Token
5. Select your **Time to SLA base URL** region. It must match the region of your Time to SLA instance.
6. Paste your **Time to SLA API token**.   
   This token is shared across the tenant. Every integration you create afterward uses it to talk to Time to SLA.

   Image — asset pipeline pending  
   Connect to Time to SLA
7. Click **Save**.  
   When the status changes to ACTIVE, you can create integrations.

   Image — asset pipeline pending  
   Time to SLA integrations

## Create an integration

1. Click **Create an integration**.

   Image — asset pipeline pending  
   Create an integration
2. In the *New integration* window, enter the following:

   - **Integration name**: Enter a unique name.
   - **Connections**: Select the connection between Jira and Salesforce for this integration.

     You can only select URLs that are authorized for your tenant and aren’t already claimed by another integration.
   - **Time to SLA scope**: Select the scope this integration uses.

     Image — asset pipeline pending  
     New integration window
3. Click **Save**.   
   The integration appears in your *Integrations* list.

   Image — asset pipeline pending  
   Integrations list after saving a new Time to SLA integration.

## Add the SLA component to a Salesforce record page

Finish setup in Salesforce so users can see SLAs on their records. Repeat these steps for each object type layout where you want SLAs to appear.

1. In Salesforce, load a record page, for example, a Case.
2. Click **Settings** > **Edit Page**.

   Image — asset pipeline pending  
   Edit page

   The Lightning App Builder loads.
3. In the sidebar, scroll to the bottom to find the **Time to SLA for Jira** component.
4. Drag the component onto the selected location for your page layout.

   Image — asset pipeline pending  
   Lightning App Builder

   In the sidebar, scroll to the bottom to find the **Time to SLA for Jira** component.
5. Check whether you have already added the **Jira Issue** component displaying Jira work items in the page layout. If not, add it next to the *Time to SLA for Jira* component.

   Image — asset pipeline pending  
   Time to SLA for Jira component
6. Click **Activation** and **Save**.
7. Go back to the record page.
8. In the Jira Issue component, click **Associate/Create**.

   Image — asset pipeline pending  
   Associate Create control in the Jira Issue component on a Salesforce record page.
9. If you have more than one connection, select the correct one under **Select a Connection.**
10. Under **Associate Jira Issue**, select a Jira Issue that already has SLAs set in Jira.
11. Enable automatic pull to allow SLAs from Jira to synchronize with Salesforce, and click **Associate.**

    Image — asset pipeline pending  
    Jira work item association settings, including connection selection and automatic pull.
12. Refresh the page to display the *Time to SLA for Jira* component with SLA details.

    Image — asset pipeline pending  
    Time to SLA for Jira component displaying SLA details on a Salesforce record page.

## Related pages

- [Set up a connection to Salesforce in Jira.](/cms_trial/space/CSFJIRA/1873379599/Set+up+a+connection+to+Salesforce+(Jira+Cloud)/)
- [Set up a connection to Jira in Salesforce](/cms_trial/space/CSFJIRA/1873346949/Set+up+a+connection+to+Jira/).
- [Map entities](/cms_trial/space/CSFJIRA/3664152459/Configure+entity+and+field+mappings+from+templates/)
- [Install the Time to SLA app.](https://appfire.atlassian.net/wiki/spaces/TTSC/pages/35684371)
- [Define SLAs in Time to SLA.](https://appfire.atlassian.net/wiki/spaces/TTSC/pages/35651691)