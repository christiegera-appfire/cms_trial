# Connect another Jira instance to BigPicture

Connecting another instance allows BigPicture on your primary instance to integrate data from more than one Jira instance.

To use additional Jira Cloud instances, you need to:

- connect them to the app
- add them to the scope of your boxes

### Prerequisites

Before you add a connection, make sure that:

- You’re an administrator of the primary Jira Cloud instance.
- You have an account on the Jira Cloud instance you want to connect, with the **Administer** and **User Picker** permissions.

## **Steps required to add another Jira Cloud instance:**

1. Navigate to **App configuration** → **Integrations** → **Connections** within BigPicture on your primary Jira Cloud instance.

   ![Screenshot of the Connections tab in BigPicture Integrations.](/cms_trial/assets/277561b9-3ac6-4ffd-b047-86ed1ea81188.png)
2. Click the **+ Add new connection** option.
3. Choose the **Jira Cloud** option.

   ![Screenshot of the Add new connection button in BigPicture Integrations.](/cms_trial/assets/a9236369-3049-4b40-a3cf-bcd39af3ac70.png)

1. You can also initiate adding an instance in **box configuration** → **Tasks** → **Work items from Jira**:

   ![Screenshot of the Add new integration button in the box configuration.](/cms_trial/assets/f7f06cef-a22b-4cd5-ac90-80088eb31a5f.png)
2. You’ll be redirected to another page, where you’ll need to select the instance you want to connect to your primary instance.

   ![Screenshot of selecting an additional instance to connect with the primary instance in BigPicture.](/cms_trial/assets/52e98b79-69d6-4627-a1ab-e6af56751c4b.png)
3. When selected, click **Accept**.
4. Once the connection is successful, you will see a message to configure the field mapping between your primary Jira Cloud instance and a connected Jira Cloud instance. Field mapping is not automatically created or copied, therefore you have to configure field mapping for each newly connected Jira instance. For more information, go to [Field mapping](/cms_trial/space/SPM/1918700586/Field+mapping/).

   1. Click **Map fields** to start field mapping configuration now. You’ll be redirected to the **App configuration** → **General** → **Fields** page.
   2. Click **Start working** if you want to continue working without configuring field mapping now.

      ![Screenshot of the Field mapping configuration message that appears once the connection is set.](/cms_trial/assets/03ee1307-1b95-430d-9357-ac1538f5bbec.png)
5. You can see your connected instance on the **Connections** page.

   ![Screenshot of the Connections page when another instance is connected.](/cms_trial/assets/2f38bc87-4b78-4baf-a8d0-3ace16d14045.png)

## **Create the webhook on the secondary Jira Cloud instance**

To create the webhook connection on the secondary Jira Cloud instance, you’ll need a webhook URL provided by our Support team. Contact [Support](https://appfire.atlassian.net/servicedesk/customer/portal/11) to get the required URL before creating the webhook.

We’re working on enabling automatic webhook registration to eliminate this manual step in the future.

1. Return to the **secondary Jira Cloud** instance browser tab.
2. Navigate to **Jira settings** → **System** and then **WebHooks**.
3. Click to **Create a WebHook**.

   ![Screenshot of creating. anew Webhook in Jira.](/cms_trial/assets/95bc70e5-019c-4c81-9a78-0d1960916d60.png)
4. Name the webhook.
5. Ensure the webhook is **enabled**.

   ![Screenshot of providing Webhook details in Jira.](/cms_trial/assets/5b8c89e1-61c3-4d33-93bf-a0db0ef1d4f5.png)
6. Paste the webhook URL provided by our [Support team](https://appfire.atlassian.net/servicedesk/customer/portal/11) into the URL field.
7. Select all the checkboxes for the events that should trigger the webhook.
8. The exception is **Exclude body**, which should be left **unchecked**.
9. To confirm, click **Create**.