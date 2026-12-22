# How can I see the Case number on the Jira issue?

## Summary

Sometimes, after configuring the Connector and an association has been made between a Jira issue and a Salesforce Case, we do not see the Case number on the Salesforce section of a Jira issue:

Image — asset pipeline pending  
Jira issue summary field without Salesforce Case number visible in connector section.

In the above screenshot, we can see the **subject** of the Case being displayed. However, we need the case number to be displayed instead.

## Environment

- Any Jira version
- The Connector for Salesforce & Jira DC and Cloud

## Diagnostics Steps

Not applicable.

## Cause

The Salesforce field to be displayed on the Jira issue is directly related to Connection configuration where we select available fields for a particular Salesforce object:

Image — asset pipeline pending  
Connector for Salesforce and Jira connection configuration showing available fields selection.

Related documentation: [Configuring Field Displays and accessing the Details Display screen](https://appfire.atlassian.net/wiki/spaces/CSFJIRA/pages/470754317/Configuring+Field+Displays+and+accessing+the+Details+Display+screen)

## Workaround

Not applicable.

## Resolution

1. Go to **Salesforce section** in Jira > **Connections** > click **Configure** on the chosen Connection.
2. Click **Fields** next to Case.

   Image — asset pipeline pending  
   Fields dialog with Case field selected in Connector for Salesforce and Jira (Cloud).
3. Move the **Case Number** field to the top to make it the primary field:

   Image — asset pipeline pending  
   Dragging Case Number field to top position in field configuration.
4. Click **Next** and then **Apply changes**.
5. Now that the **Case Number** field has been chosen as the primary field, we will see it in the Jira issue as expected:

   Image — asset pipeline pending  
   Jira issue displaying Case Number as the primary field.