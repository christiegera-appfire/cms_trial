# Configuring Jira cascading fields to work with Salesforce dependent fields

Connector for Salesforce & Jira supports synchronization of cascading fields in Jira with dependent fields in Salesforce.

There are four modes of synchronization types supported:

- Jira Parent - Salesforce Picklist
- Jira Child - Salesforce Picklist (Legacy)
- Merged
- Cascading

## Requirements

Value mappings need to use the exact IDs as shown on the Salesforce page, with the correct case (IDs are case-sensitive) and with no spaces before or after the value. For example,  `00590002fBnyAAE`  is not the same as  `00590002fbnyaae`.

### Jira

- Cascading select lists

Cascading select lists are a type of Jira custom field. Read more on how to [create custom fields in Jira](https://confluence.atlassian.com/adminjiracloud/create-a-custom-field-991923727.html).

### Salesforce

- Salesforce Picklist

Salesforce Picklist fields can be dependent fields. Read more on how to [create dependent fields in Salesforce](https://help.salesforce.com/articleView?id=fields_defining_field_dependencies.htm&type=5).

## Cascading field mapping modes

### Jira Parent - Salesforce Picklist

This mode lets you synchronize only the Parent value of your Jira cascading select list to a Salesforce picklist (dependent or non-dependent picklist).

- You are not able to synchronize bi-directionally in this mode.
- You are not able to update based on the Child value of your Jira cascading select list.

Image — asset pipeline pending  
Limitation - Jira cascading field parent cannot update based on Salesforce dependent field child

### Jira Child  - Salesforce Picklist (Legacy)

This mode used to be the default behavior of the app if a Jira Cascading list was selected in the mapping.

This mode lets you synchronize only the Child value of your Jira cascading select list to a Salesforce picklist field (dependent or non-dependent picklist).

- The synchronization only works in one direction, from Jira to Salesforce.
- You are **not** able to update based on the Parent value of your Jira cascading select list.

Image — asset pipeline pending  
Limitation - Jira cascading field child cannot update based on Salesforce dependent field parent

### Merged

Merge mode lets you synchronize a combination of the Parent and Child value of your Jira cascading field to a Salesforce picklist field (Parent/Child or non-dependent picklist).

- You are able to synchronize bi-directionally in this mode.
- You are **not** able to update based on the Jira Cascading Child values.
- The Jira value mapping format required for this mode is: `Parent Option;Child Option`.

Image — asset pipeline pending  
Merged mode value mapping format showing Parent OptionChild Option syntax for Connector for Salesforce and Jira (Cloud).

### Cascading

This mode lets you synchronize the field values in a fully cascading manner.

You can define the Parent value of your Jira cascading select list to a Salesforce picklist value (Parent or non-dependent picklist), and the Child value of your Jira cascading select list to another Salesforce picklist (Child or a non-dependent picklist).

- You are able to synchronize bi-directionally in this mode.
- You are required to choose the corresponding Salesforce child and parent fields to use this mode.

Image — asset pipeline pending  
Cascading mode configuration showing parent and child field selection in Connector for Salesforce and Jira (Cloud).

Be aware that switching between synchronization modes will result in losing existing field value mappings. You will also be required to select a second (dependent) picklist when switching from either of the first 3 modes to the Cascading mode.

### Create a Cascading field mapping

1. Select a Jira cascading select list custom field in the field mapping.

   Image — asset pipeline pending  
   Field mapping
2. Select the appropriate synchronization mode that fits your use case.

   Image — asset pipeline pending  
   Sync mode
3. Select the corresponding Salesforce field(s).  
   Depending on the Sync mode selected, you can either select only the Salesforce field or also the dependent field.

   Image — asset pipeline pending  
   Field mapping dialog for selecting Salesforce dependent fields in Connector for Salesforce and Jira (Cloud).
4. Click **Add field mapping** to add the newly created field mapping.
5. For the field mapping you just created, click **Menu** (▢) > **Configure**.

   Image — asset pipeline pending  
   Menu options for configuring a cascading field mapping in Connector for Salesforce and Jira (Cloud).
6. Add the **Parent** or **Child** values for both Jira and Salesforce and click **Add**.

   Image — asset pipeline pending  
   Cascading field mapping dialog with Parent and Child value fields in Connector for Salesforce and Jira.
7. Click **Configure** when you are done.
8. Click **Save** to apply your changes.