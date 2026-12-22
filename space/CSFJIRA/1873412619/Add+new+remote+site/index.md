# Add new remote site

Add a Remote Site to allow a safe connection from Salesforce to your Jira.  
If you're using Jira Cloud, Salesforce must connect to an intermediary server we host.

### **Before you start**

Make sure you have:

- Administrator rights in Salesforce - only administrators can set up the integration
- [Installed the Connector app in Jira](/cms_trial/space/CSFJIRA/1873412370/Install+the+Connector+in+Jira+Cloud/)
- [Set up your integration in Jira](/cms_trial/space/CSFJIRA/1873412559/Set+up+your+integration/)
- [Installed the Jira for Salesforce package in Salesforce](/cms_trial/space/CSFJIRA/1758232704/Install+the+Salesforce+package+in+Salesforce/)

### Configuration

1. In Salesforce, in the upper right corner, click the gear icon (▢) and select **Setup**.
2. In the **Quick Find** box, type `Remote Site Settings`.

   Image — asset pipeline pending  
   Remote Site Settings
3. From the results, click **Remote Site Settings**.
4. Click **New Remote Site** on the *All Remote Sites* screen.

   Image — asset pipeline pending  
   All Remote Sites screen with New Remote Site button for Connector for Salesforce and Jira (Cloud)
5. On the **Remote Site Edit** screen, enter the following details:  
   To ensure connectivity regardless of your data residency location, we recommend adding two remote sites for Jira Cloud:

   - **Remote Site Name:** `Global`  
     **Remote Site URL:** `https://sfjc.integration.appfire.app` (Global)

     Image — asset pipeline pending  
     Remote Site configuration entry for Global URL https - - - sfjc.integration.appfire.app
   - **Remote Site Name:** `Europe`  
     **Remote Site URL:**  `https://eu-sfjc.integration.appfire.app` (Europe location)

     Image — asset pipeline pending  
     Remote Site configuration entry for Europe URL https - - - eu-sfjc.integration.appfire.app

1. Click **Save**

## Next steps

- [Set up a connection to Jira](/cms_trial/space/CSFJIRA/1873379599/Set+up+a+connection+to+Salesforce+(Jira+Cloud)/)
- [Use Jira Issues NextGen with Lightning Experience](/cms_trial/space/CSFJIRA/1873543771/Use+Jira+Issues+(NextGen)+with+Lightning+Experience/)