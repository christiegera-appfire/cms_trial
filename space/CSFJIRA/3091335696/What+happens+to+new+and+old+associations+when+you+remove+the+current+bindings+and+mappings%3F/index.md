# What happens to new and old associations when you remove the current bindings and mappings?

## **Use case**

Your organization wants to stop linking new Salesforce records to Jira projects, but you still need existing Jira issues to send updates back to Salesforce.

How do you maintain existing connections while preventing new ones?

**Without bindings/mappings, the connector cannot:**

- Push data to Salesforce
- Pull data from Jira
- Create new records
- Associate existing records

| **On this site:** |
| --- |

## Recommended solution: Project filtering

The best way to tackle this is project filtering in the Salesforce package configuration rather than removing bindings entirely. This method lets you control visibility and access without breaking existing integrations.

1. Filter specific projects from the Lightning component.   
   For detailed instructions, see [Filter Projects in the Create Jira Issue dialog box](/cms_trial/space/CSFJIRA/1873511284/Filter+projects+in+the+Create+Jira+Issue+dialog+box/).
2. Set your Jira issue to be not editable.

   - Add the **jira.issue.editable** property to the status (not the transition).
   - Set the **jira.issue.editable** property value to **false.**
3. Configure Salesforce.

   - Create a readonly record type.
   - Assign this record type to profiles when the record is closed (or in another end status)

## What happens if you remove the mappings

If you remove mappings and bindings, the Connector cannot push data, pull data, create records, or associate records for both new and existing connections.

If you choose to remove mappings and bindings instead of using project filtering, here's what you'll experience:

- The associations appear in Jira under the **Connector for Salesforce** association tab.
- The appear button shows the Salesforce information.
- The **Configure** button remains available (but you cannot change the configuration).
- The **Push** and **Pull** buttons are disabled.

  Image — asset pipeline pending  
  Connector for Salesforce and Jira (Cloud) interface with Push and Pull buttons disabled.

#### You cannot create a Salesforce object

If mappings or bindings are missing, you encounter the following error when trying to create new Salesforce objects. The system cannot establish the necessary connections without these configurations.

Image — asset pipeline pending  
Error message displayed when creating Salesforce objects without required bindings and mappings.

#### You cannot associate

Without proper bindings, you cannot create new associations between Salesforce records and Jira work items.

Image — asset pipeline pending  
Error message preventing new associations between Salesforce records and Jira without proper bindings.

**If you try to push from Salesforce from an existing association**

Existing associations can’t push updates if you remove the underlying mappings and bindings.

Image — asset pipeline pending  
Error message when existing associations attempt to push updates after removing mappings and bindings.

#### Configure button

The **Configure** button shows limited options. The system maintains the connection but restricts modification capabilities.

Image — asset pipeline pending  
Configure button in Connector for Salesforce and Jira (Cloud) showing limited options with restricted capabilities.

## What happens if you remove the bindings:

- The **Push**, **Pull**, **Configure**, and **Details** buttons are greyed out for old associations.
- The **Create** and **Associate** buttons are not visible.

Image — asset pipeline pending  
Connector for Salesforce and Jira (Cloud) interface with Create and Associate buttons hidden.