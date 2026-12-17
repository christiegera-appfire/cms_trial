# Workday integration

Integrating BigPicture with Workday allows for automated synchronization of employee absences, ensuring that project timelines are always up to date.

## Integrate BigPicture with Workday

After integration, Workday data becomes the primary source of absences. Resources are matched based on their work email in both Atlassian and Workday. Absences need to be approved in Workday to be reflected in BigPicture.

### Full integration

When all resources are managed in Workday, integration with Workday fully replaces BigPicture absences. Once the integration is active, manual adjustments in BigPicture are disabled to prevent inconsistencies.

### Partial integration

If some resources are not in Workday, you can still manage their data manually in BigPicture. Partial integration lets you be flexible in resource management across systems. Users who are in Workday are mapped with BigPicture by their email addresses.

### Step-by-step instructions

To integrate BigPicture with Workday:

1. You need to configure Workday integration.

   1. Go to **App Configuration** > **Integrations** > **Workday**.

      ![integrations-workday.png](/cms_trial/assets/b2ec8632-7547-4b21-82f8-d496a180a6ac.png)
   2. To get your Workday credentials, follow the steps described in the **Configure REST API in Workday** section below.
   3. Once you completed the steps in the **Configure REST API in Workday** section below and have all the credentials, provide:

      1. **Client ID**
      2. **Client Secret**
      3. **Refresh Token**
      4. **Workday REST API Endpoint**
      5. **Token Endpoint**
   4. Specify a start date for the **Start sync with Workday from** field. From that date onward, BigPicture absences will be replaced, and Workday data will become the primary source of absences.
   5. When ready, click **Save**.

      ![Screenshot of the Workday integration page.](/cms_trial/assets/df7901c4-ecfe-4ee3-b7d0-622bdcf8e130.png)

## Configure REST API in Workday

### Register API client for integrations

You need to be a Workday administrator to complete the following steps:

1. Search for **Register API Client for Integrations** in Workday's search field.
2. Select the **Register API Client for Integrations** task to access the registration page.
3. Enter a name for your API client in the **Client Name** field.
4. Select the **Non-Expiring Refresh Tokens** option.
5. Select **Scope (Functional Areas)**.
6. Click **OK** to generate the Client ID and Client Secret.

   ![image-20241016-110013.png](/cms_trial/assets/41fd6ac4-3bd1-44e4-928c-450f05733166.png)
7. Save the **Client Secret** and **Client ID**.
8. When saved, click **Done**.

   ![workday8.png](/cms_trial/assets/31888cc7-d708-40b2-8641-a7664259ab04.png)
9. Navigate to the **API Clients for Integrations** tab.
10. Select the **API client** you registered in the previous steps.
11. Click the **… More actions** menu next to the client name and go to **API Client** > **Manage Refresh Tokens for Integrations**.

    ![workday11.png](/cms_trial/assets/89e804bd-c2ff-468f-af00-0a6d0b54b4ce.png)
12. Use your existing **Integration System User (ISU) account** or create a new one for the integration. When ready, click **OK**.

    ![workday12.png](/cms_trial/assets/a2dc35c8-83a2-41e5-abf4-1155ee751d72.png)
13. Select the **Generate New Refresh Token** option and click **OK**.

    ![workday13.png](/cms_trial/assets/f22b7e68-a71d-471f-9f46-df80783938d5.png)
14. Copy the **Refresh token** from the **Successfully Regenerated Refresh Token** page.

    ![workday14.png](/cms_trial/assets/06402396-316d-4db4-97f3-09a996e91244.png)
15. Click **Done** to complete the process. After completing the steps above, you should have the Client ID, Client Secret, and Refresh Token.

### Get Workday REST API endpoint

To understand where the API endpoints come from, refer to the [Workday REST API](https://doc.workday.com/admin-guide/en-us/integrations/workday-rest-api/rest-api-fundamentals/dan1370797985682.html) page.

The Workday REST API base path format is:

`https://{tenantHostname}/api/{serviceName}/{version}/{tenant}`

**How to determine your tenant’s REST API path:**

**{tenantHostname}**

- The hostname of the Workday REST web service. You can use the **View API Clients** task to get the hostname.

*Example*: If the **Workday REST API Endpoint** on **View API Clients** displays `https://services1.myworkday.com/ccx/api/v1/gms` the hostname is `services1.myworkday.com`.

**{serviceName}**

- The name of the Workday REST web service. You can find the service names in the [Workday REST Services Directory](https://community.workday.com/sites/default/files/file-hosting/restapi/index.html#absenceManagement/v1/get-/workers).

**{version}**

- The version of the Workday REST web service. You can find the service versions in the [Workday REST Services Directory](https://community.workday.com/sites/default/files/file-hosting/restapi/index.html#absenceManagement/v1/get-/workers).

**{tenant}**

- The name of your tenant.

#### Workday REST API for time off details

1. Go to the **Workday REST Services Directory** and find the path for absence details.

   ![workday-rest-api1.png](/cms_trial/assets/5b40640b-5234-41c9-a91b-0a4f6503e2d2.png)
2. This example will use the path: `/workers/{ID}/timeOffDetails`
3. Add the above path to your tenant’s API endpoint. It should look similar to: `https://services1.myworkday.com/ccx/api/absenceManagement/v1/gma/workers/{ID}/timeOffDetails`
4. Use an API platform (e.g. Postman) to retrieve the access token.
5. Use the access token to GET REST API time off details.

## Synchronization rules

Synchronization takes place automatically once a day.

If you want to manually synchronize data:

1. Go to **BigPicture Administration** > **Resources** > **Individuals**.
2. Click the **Synchronize with Workday** button.

   ![Screenshot of the Synchronize with Workday button.](/cms_trial/assets/29e3bae4-f402-4968-931d-07f7b13ce1dc.png)
3. The synchronization is in progress. You will be informed when the process is completed.

## Remove Workday integration

To remove Workday integration:

1. Go to **App Configuration** > **Integrations** > **Workday**.
2. Click **Remove integration** at the bottom of the page.

   ![Screenshot of the Remove integration button on the Workday integration page in BigPicture.](/cms_trial/assets/d282be53-ecf9-4a75-8694-636502cc564f.png)
3. When you remove Workday integration, the absences already synchronized will remain in BigPicture, so none of your data will be lost. However, the integration will be removed, and new data will no longer be synchronized.
4. To confirm, click **Remove**.

   ![remove-workday-integration.pngaScreenshot of the Remove integration button on the Workday integration page in BigPicture.](/cms_trial/assets/a9bf4708-7002-418a-a0d5-bc0d333aecac.png)

## Absences management in BigPicture

After integration with Workday, you **can’t** manually add absences for users managed by Workday in BigPicture. If a user **isn’t** managed in Workday, you can still manually manage their absences in BigPicture.

The **Add absence** button is disabled on:

- **My settings** > **Absences**

  ![my-setting-absences-disabled.png](/cms_trial/assets/496ddec5-1bb4-4c42-a07d-1df2b8ef48c7.png)
- **BigPicture Administration** > **Resources** > **Individuals** > **Resource’s page**

  ![individual-page-absences-disabled.png](/cms_trial/assets/ccb234c2-619b-4ab6-9438-15238c686d66.png)
- **Resources module** > **Right-click on a task** > **Add absence**

  ![resources-module-absence-disabled.png](/cms_trial/assets/a4107ad7-daf8-4676-bf1e-5bdf38637c4a.png)
- **Resources module** > **Right-click on an individual** > **Add absence**

  ![resources-module-add-absence-disabled.png](/cms_trial/assets/73319a6d-3eed-439c-ba20-016bd70b37ed.png)