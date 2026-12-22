# Troubleshoot invalid bindings and mappings

Bindings and mappings in Connector for Salesforce & Jira can become invalid when your Jira or Salesforce configuration changes. For example, this can happen when you delete a Jira work item type or field, or when you migrate from Jira Data Center to Jira Cloud.

Invalid mappings can cause errors when configuring bindings or synchronizing data between Jira and Salesforce.

This article explains how to identify invalid bindings and mappings and resolve common configuration issues.

## Why do bindings and mappings become invalid?

Bindings connect Jira spaces to Salesforce connections. Mappings define which Jira work item types, fields, and values correspond to Salesforce objects, fields, and values.

A binding or mapping can become invalid when:

- A Jira space, work item type, or field referenced by a mapping has been deleted or is no longer available through the connection.
- A Salesforce object or field used in a mapping has been removed or is no longer available through the connection.
- You migrate from Jira Data Center to Jira Cloud. Migrated bindings can contain references to work item types or fields that do not exist in the Cloud environment or are not available in the corresponding Jira space.

## Find invalid bindings and mappings

You can use the filter on the Bindings page to identify bindings that contain invalid configuration.

1. In Jira, go to **Settings > Apps**.
2. Under **Connector for Salesforce**, select **Bindings**.
3. Click the **Show only invalid bindings** filter to display bindings that contain invalid items.

   Image — asset pipeline pending  
   Show only invalid bindings filter on Connector for Salesforce and Jira Bindings page.
4. Review the bindings displayed in the list:

   1. If the Jira space no longer exists, the binding is grayed out and cannot be edited.   
      To remove it, click **Menu** (▢) > **Delete**.

      Image — asset pipeline pending  
      Invalid binding with the option to delete it
   2. If the binding is editable, it contains some invalid mappings that need to be reviewed.   
      Click **Menu** (▢) > **Edit** to identify and resolve the invalid mappings.

      Image — asset pipeline pending  
      Binding menu with the Edit option

## Search bindings

If you have multiple bindings, use the search field on the **Bindings** page to find the one you need.

Image — asset pipeline pending  
Search

Enter a Jira space name or Salesforce connection name in the search field. The list updates automatically to show matching bindings. Search is not case-sensitive, and you can enter part of a name.

The page header, search field, and other controls remain visible as you scroll through the bindings list.

## Resolve invalid mappings

If a Jira work item type, Salesforce object type, or a field used in a mapping has been deleted or is no longer available, edit or remove the affected mapping.

1. Click the **Show only invalid mappings** filter to display entity mappings that contain invalid items.

   Image — asset pipeline pending  
   Show only invalid mappings filter
2. Review the entity mappings displayed in the list. Depending on the error, you may need to remove invalid entity mappings or open an editable mapping to fix its field mappings.

   1. If an entity mapping references a Jira work item type or Salesforce object type that is no longer available, the entity mapping is flagged. If you still need the mapping, check whether you can make the missing entity available again in Jira or Salesforce, or map it to a different entity type.   
      Otherwise, remove the mapping using one of these options:

      - To remove a single mapping, click the **Delete** (▢) icon next to it.
      - To remove all affected mappings at once, click **Delete all invalid**.  
        The button only removes entity mappings that can no longer work. It keeps valid mappings that contain invalid field mappings, so you can fix those field mappings yourself.

      Image — asset pipeline pending  
      Options for removing invalid entity mappings
   2. If an entity mapping is editable, click it to open the *Field mapping* window.  
      Review the flagged field mappings and choose one of the following actions:

      1. To remove an invalid field mapping, click **Menu** (▢) > **Delete**.

         Image — asset pipeline pending  
         remove an invalid field mapping
      2. To fix an invalid field mapping, select an existing field from the dropdown.

         Image — asset pipeline pending  
         Field selection dropdown for correcting an invalid mapping
3. After resolving all invalid mappings, click **Save** to apply your changes.

Before deleting a binding or mapping, make sure you no longer need it. Removing bindings or mappings can affect synchronization between Jira and Salesforce.

## Related documentation

- [Bind a space to a connection (Jira Cloud)](/cms_trial/space/CSFJIRA/1873379785/Bind+a+space+to+a+connection+(Jira+Cloud)/)
- [Configure entity and field mappings from scratch](/cms_trial/space/CSFJIRA/3664152584/Configure+entity+and+field+mappings+from+scratch/)
- [Configure entity, field and value mappings](/cms_trial/space/CSFJIRA/1854180614/Configure+entity%2C+field%2C+and+value+mappings/)