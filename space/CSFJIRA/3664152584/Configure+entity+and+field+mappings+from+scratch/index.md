# Configure entity and field mappings from scratch

If your use case is not following any of the provided templates, you can start building your own mapping the way you need it. In this article, we'll guide you in creating a mapping for a custom work item type.

## Before you start

Make sure you have:

- Administrator rights in Jira - only administrators can set up the mappings
- Added all required Salesforce objects to be available in Jira, see more [Available Salesforce objects](/cms_trial/space/CSFJIRA/1853653945/Configure+connection+settings/).
- Created a [Binding between a project and a connection](/cms_trial/space/CSFJIRA/1873379785/Bind+a+space+to+a+connection+(Jira+Cloud)/).
- Understand Jira field-type compatibility with Salesforce field types to map fields correctly. Visit the [Jira Field Type to Salesforce Field Type compatibility](/cms_trial/space/CSFJIRA/1522369149/Jira+field+type+to+Salesforce+field+type+compatibility/) page to learn more.

### 1. Configure entity mappings

1. In the *Entity mapping* step, click **Create** underthe **Create from scratch** option.

   Image — asset pipeline pending  
   Create from scratch option
2. Select the **Jira work item type** and the corresponding **Salesforce object type**.  
   For example, select a custom *Technical debt* Jira work item type and a case as the Salesforce object type to associate Jira tasks with Salesforce *case* records.

   Image — asset pipeline pending  
   entity mapping
3. Click **Add entity mapping**.

   Image — asset pipeline pending  
   Add entity mapping
4. Repeat the steps until you have mapped all required entities.

### 2. Configure field mappings

1. Click the entity mapping you have created, for example, **Technical debt****-> Case** mapping.

   Image — asset pipeline pending  
   field mappings
2. Select the **Jira fields** that match the corresponding **Salesforce fields**.   
   The example below matches:

   - the **Summary** *Jira field* to the **Subject** *Salesforce field*
   - **Description** to **Description**
   - **Priority** to **Priority**

     Image — asset pipeline pending  
     Jira and Salesforce field mappings for Summary, Description, and Priority.
3. Click **Add field mapping**.
4. Customize the **Sync direction** by clicking the arrow buttons if needed.  
   For example, configure the sync direction for *Priority* to synchronize fields only from Salesforce to Jira because the Salesforce support team decides the task priority. For the **Description** and **Summary** fields, keep the default bidirectional synchronization.   
   For details, check [Create inbound-only or outbound-only mappings](/cms_trial/space/CSFJIRA/3664152584/Configure+entity+and+field+mappings+from+scratch/).

   Image — asset pipeline pending  
   Sync direction

### 3. Set default value

Before synchronizing data between Jira and Salesforce, decide how to handle field values not covered by the mapping. Setting default values and actions lets you choose whether you want to copy the original value, force a custom value, leave it empty (if allowed), or raise an error to ensure all field values are synchronized according to your needs. Choose one of the following options:

- **Copy value**:Connector copies and uses the original field value from the source to the destination system. (This is the default option.)   
  For example, to match Jira work item statuses with their Salesforce equivalents, this option sets a Jira work item’s *In Progress* status to *In Progress* in Salesforce.
- **Set value**: Connector assigns a predefined value of your choice for the field.   
  For example, if you want all Jira work items to have *UI* as their component in Salesforce, regardless of their original component, you can set *UI* as a default component in Salesforce. This ensures consistent categorization of Jira work items in Salesforce.
- **Set empty**: Connector sets the field value to empty. This option is not available for required fields that need to have their value set.
- **Raise error**: Connector raises an error, and synchronization fails.

When creating a Jira work item from Salesforce, field values are filled based on the mapping or default values you’ve set. However, the Priority field is an exception.

Jira doesn’t allow the **Priority** field to be empty, so it always has a default value set. If the **Priority** field is empty in Salesforce, the value is populated with the Jira default priority instead of the one set in the Connector for Salesforce & Jira. The correct Priority value, as configured in the Connector, will only synchronize after pushing from Salesforce.

To define default values:

1. Click the **Menu** (▢) icon next to the selected Jira and Salesforce field mapping and select **Configure**.

   Image — asset pipeline pending  
   Field mapping menu showing the Configure option.
2. Select a **Jira** **default** and **Salesforce default** value:

   - **Copy value**
   - **Set value** (requires entering your preferred value)
   - **Set empty**
   - **Raise error**

     Image — asset pipeline pending  
     Configuration options for Jira and Salesforce default field values.
3. Click **Configure**.

### 4. Configure value mappings

Additionally, you can define specific value mappings to match Jira and Salesforce field values to make sure the values are translated to the existing terminology. For example:

- Mapping the Jira priority *Highest* with Salesforce priority *Critical*.
- Mapping the Jira component *UI* with Salesforce Case Reason *User Interface*.

If the value is not mapped, Connector for Salesforce & Jira continues according to the defined [default values](/cms_trial/space/CSFJIRA/3664152584/Configure+entity+and+field+mappings+from+scratch/).

To map field values:

1. Click the **Menu** (▢) icon next to the selected Jira and Salesforce Field mapping and select **Configure**.

   Image — asset pipeline pending  
   Field mapping menu with the Configure option.
2. Enter Jira and Salesforce values accordingly.  
   For example:

   - *Highest* to *Critical*
   - *High* to *High*
   - *Medium* to *Medium*
   - *Low* to *Low*

     Image — asset pipeline pending  
     Value mappings between Jira and Salesforce priority values.
3. If the Jira field value is of user type, select available Jira users from the dropdown list.

   Image — asset pipeline pending  
   Jira user selection for a user-type field mapping.
4. Click **Add**.
5. Click **Configure**.

### 5. Create inbound-only or outbound-only mappings

By default, a field mapping applies in both directions: a change in Jira updates Salesforce, and a change in Salesforce updates Jira. However, some fields may need to flow in one direction only. For example, you may want agents to update case descriptions in Salesforce without those changes overwriting content in Jira, or the other way around. You can also configure separate value mappings for each direction (inbound or outbound). This also lets you map values in a one-to-many relationship. Create two records for the same field, one for each direction, and then proceed with configuring the value mappings.

For example:

1. Map the **Components** Jira field to the **Case Reason** Salesforce field separately for each direction (inbound or outbound).

   Image — asset pipeline pending  
   Entity and field mapping configuration in Connector for Salesforce and Jira with outbound-only mapping example.
2. For inbound-only mapping, map, for example, **UI** Jira task value with the **User Interface** Case Reason Salesforce value.

   Image — asset pipeline pending  
   Inbound mapping between the Jira UI component and Salesforce User Interface case reason.

   Image — asset pipeline pending  
   Entity and field mapping configuration in Connector for Salesforce and Jira with outbound-only mapping example.
3. For outbound-only mapping, map, for example, **Installation** Jira task value with the **Packaging** Case Reason Salesforce value.

   Image — asset pipeline pending  
   Outbound mapping between the Jira Installation component and Salesforce Packaging case reason.

   Image — asset pipeline pending  
   Entity and field mapping configuration in Connector for Salesforce and Jira with outbound-only mapping example.

## Next steps

- [Associate Salesforce records from Jira](/cms_trial/space/CSFJIRA/3663725288/Associate+Jira+work+items+with+Salesforce+records+from+Jira/)