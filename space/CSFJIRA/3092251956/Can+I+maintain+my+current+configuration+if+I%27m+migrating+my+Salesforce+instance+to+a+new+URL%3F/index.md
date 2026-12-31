# Can I maintain my current configuration if I'm migrating my Salesforce instance to a new URL?

1. Revoke your current Connection to Salesforce.

   ![Revoke Connection button in Connector for Salesforce and Jira (Cloud) settings for Salesforce URL migration.](/cms_trial/assets/5a73901f-9f5d-47ff-a906-c01f2d42b8d8.png)
2. Reauthorize the Connection.

   ![Reauthorize Connection interface in Connector for Salesforce and Jira (Cloud) after Salesforce URL change.](/cms_trial/assets/186545c3-d490-4ae9-967f-bb92c33039ab.png)

Your configuration and bindings will be maintained. Please ensure that the Instance URL is pointing to your new Salesforce URL.

You will also need to reauthorize the connection in Salesforce by regenerating an API access token and applying it in Salesforce. For more information, consult the following documentation:

- [Setting up a connection to Jira](/cms_trial/space/CSFJIRA/1873346949/Set+up+a+connection+to+Jira/)