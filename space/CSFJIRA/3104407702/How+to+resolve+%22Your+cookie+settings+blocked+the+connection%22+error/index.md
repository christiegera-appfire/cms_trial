# How to resolve "Your cookie settings blocked the connection" error

## Summary

After you [Set up a connection to Salesforce](https://appfire.atlassian.net/wiki/spaces/CSFJIRA/pages/470754669) and click **Authorize**, you are redirected to `sfjc.integration.appfire.app`, and the `Your cookie settings blocked the connection error` is displayed. From here, click **See how to adjust your browser settings** to open this document page, or click **Contact support** to open our support portal.

Image — asset pipeline pending  
Connector for Salesforce & Jira cookie settings blocked connection error dialog

## Environment

- Jira version: All
- Add-on version: All

## Cause

This error is caused by a setting in the browser that blocks third-party cookies.

## Resolution

To fix the issue, please ensure the following setting is disabled in the browser settings:

- In *Google Chrome*:

  1. Click **Customization**▢> **Settings**.
  2. Under the *Privacy and security* section, click **Cookies and other site data**.
  3. Ensure the **Block Third Party Cookies** option is not selected (unchecked).

     Image — asset pipeline pending  
     Chrome Privacy and Security settings with Block Third Party Cookies option
- In *Safari*:

  1. Go to **Preferences** (Command + ,) > **Privacy.** Uncheck the **Prevent cross-site tracking** option.

     Image — asset pipeline pending  
     Safari Privacy preferences with Prevent cross-site tracking option