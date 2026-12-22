# Can I maintain my current configuration if I'm migrating my Salesforce instance to a new URL?

1. Revoke your current Connection to Salesforce.

   Image — asset pipeline pending  
   Revoke Connection button in Connector for Salesforce and Jira (Cloud) settings for Salesforce URL migration.
2. Reauthorize the Connection.

   Image — asset pipeline pending  
   Reauthorize Connection interface in Connector for Salesforce and Jira (Cloud) after Salesforce URL change.

Your configuration and bindings will be maintained. Please ensure that the Instance URL is pointing to your new Salesforce URL.

You will also need to reauthorize the connection in Salesforce by regenerating an API access token and applying it in Salesforce. For more information, consult the following documentation:

- [Setting up a connection to Jira](/cms_trial/space/CSFJIRA/1873346949/Set+up+a+connection+to+Jira/)