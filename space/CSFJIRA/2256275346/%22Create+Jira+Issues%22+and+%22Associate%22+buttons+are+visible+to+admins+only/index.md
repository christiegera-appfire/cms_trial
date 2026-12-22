# "Create Jira Issues" and "Associate" buttons are visible to admins only

## Summary

Under Salesforce Lightning Experience, the **Create Jira Issues** and **Associate** buttons are only visible to admins.

Image — asset pipeline pending  
Salesforce Lightning Experience showing Create Jira Issues and Associate buttons.

## Environment

- Jira Cloud
- Jira DC

## Cause

Cloud

The user's profile doesn't have the **Apex Class** access permission enabled for JCFS classes.

DC

The user's profile doesn't have the **Apex Class** access permission enabled for JSFS classes.

## Resolution

Cloud

1. Identify the users who aren't able to see the **Create Jira Issues** and **Associate** buttons.  
   In Salesforce, go to **Setup > Users > Profiles >** click on the users' profile.
2. Look for and edit **Enabled Apex Class Access**.
3. Make sure all JCFS classes have been added to the **Enabled Apex Classes** column.

   Image — asset pipeline pending  
   Salesforce Enabled Apex Classes list with JCFS classes added.

   Image — asset pipeline pending  
   Salesforce configuration showing JCFS classes in Enabled Apex Classes column.
DC

1. Identify the users who aren't able to see the **Create Jira Issues** and **Associate** buttons.  
   In Salesforce, go to **Setup > Users > Profiles >** click on the users' profile.
2. Look for and edit **Enabled Apex Class Access**.
3. Make sure all JSFS classes have been added to the **Enabled Apex Classes** column.

   Image — asset pipeline pending  
   Salesforce setup showing JSFS classes in Enabled Apex Classes for Connector.

   Image — asset pipeline pending  
   Salesforce configuration with JSFS classes added to Enabled Apex Classes.