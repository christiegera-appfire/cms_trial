# Error message access forbidden api is shown

## Summary

When accessing some of the Connector configuration pages or trying to do a search, an error message "Access Forbidden: API is disabled for this user" is shown.

Image — asset pipeline pending  
Access Forbidden error message on Connector for Salesforce and Jira (Cloud) configuration page.

Image — asset pipeline pending  
Access Forbidden API disabled error message closeup.

Image — asset pipeline pending  
Salesforce user profile or settings page showing API access configuration.

## Environment

- JIRA Cloud

  ​​

## Diagnostics Steps

Check whether the Salesforce user being used for the Authorization has the "API Enabled" option enabled (ticked), either in their Profile or Permission Sets.

Image — asset pipeline pending  
Salesforce Profile showing API Enabled checkbox checked for user authorization.

## Cause

The Salesforce user being used for connection authorization does not have the "API Enabled" option ticked in their Profile or Permission sets.

## Workaround

Not applicable.

## Resolution

Edit the Salesforce user's Profile or Permission sets to enable the option.