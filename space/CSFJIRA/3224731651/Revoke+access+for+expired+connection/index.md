# Revoke access for expired connection

## Summary

A connection between Salesforce and Jira can expire for two reasons:

- **Credential rotation:** Appfire rotates tokens for the Salesforce Connected App used by Connector for Salesforce & Jira for security. This affects **all** your connections, so repeat these steps for each one.
- **Inactivity:** Salesforce automatically expires refresh tokens after 30 days of inactivity.

## **Symptoms**

- The error *Salesforce authorization failed appears.* Automated workflows and data syncs between Salesforce and Jira stop working until you reauthorize the connection.
- The status displays as Expired on the *Connections* page
- Salesforce content in Jira doesn't load or sync, and automated workflows stop

## Impact

The connection between Salesforce and Jira stops working, and all automated workflows and data syncs that rely on it will fail until an administrator reauthorizes it.   
**No data is lost**. Existing Salesforce and Jira records are not affected. Only new syncs and automated workflows are paused until the connection is reauthorized. If you aren't a Jira administrator, contact your Jira administrator.

## **Before you start**

You’ll need:

- Jira administrator permissions - only Jira administrators can revoke and reauthorize connections.
- A Salesforce user who can sign in and authorize the connection.
- Salesforce administrator permissions, only if you use Jira connections in Salesforce (to change the access token).

## Check connections

1. Select **Apps** from the left sidebar in Jira.
2. Select the **More actions** (**…**) next to Connector for Salesforce, then select **App settings**.
3. Under *Connector for Salesforce and Jira*, select **Connections**.   
   The *Connections* page displays.

   ![Connections](/cms_trial/assets/db30de5f-7ee9-44c3-9bb6-19aa563e35f7.png)
4. An expired connection shows the status Expired.

## Re-authorize the connection

1. On the Connections page, select **Revoke access** for the expired connection.

![image-20261201-115113.png](/cms_trial/assets/e2d63677-80f2-4f04-9eda-5219614057f0.png)

1. Click **Revoke** toconfirm. The status changes to Not Authorized.
2. Click **Authorize and continue**.
3. Sign in with Salesforce credentials.
4. When the import window appears close it with the **X** button in the top right corner. **Don't select Save**.

Make sure you close the window with the **X** button. If you click save, the objects imported with your configuration data will be overwritten.

![image-20261201-091621.png](/cms_trial/assets/0722e0b6-b3d9-4b4c-b64c-bd4ddbf8e2b4.png)

1. Repeat the steps for each expired connection.

### **Change the Access Token in the Salesforce connection**

This step is required if you use the Jira connections in Salesforce.

1. In Salesforce, click **Settings**> **Setup**.
2. In the sidebar, use **Quick Find** to find *Package* and go to **Installed Packages**.
3. Look for *Jira Cloud for Salesforce* and click **Configure**.
4. Click **Change access token** next to the connection and keep the Salesforce window open.

   ![Change access token ](/cms_trial/assets/02595f90-80d2-46fb-9b57-62f4eedd7e29.png)
5. Switch to Jira and go to **Apps** from the left sidebar.
6. Under *Connector for Salesforce*, click **Connections**.
7. Click **Menu** (▢)> **API Access Token.**

   Image — asset pipeline pending  
   API Access Token
8. The *API Access Token*dialog window appears with the **Salesforce access token.** Copy the Salesforce access token and save it to paste it in the next step.

   ![image-20261201-115416.png](/cms_trial/assets/fc41dbe6-2a53-4d82-ac26-f4ea8f548298.png)
9. Under **Access Token** in the *Change Access Token* window, paste the new Salesforce Access Token you have just copied in step 9.

![Access Token ](/cms_trial/assets/4d02b435-6596-4af9-8e7b-b08a7be44ea5.png)

1. Click **Save**.