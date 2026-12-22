# Send Reporter/Assignee name to Salesforce

## Purpose

We will discuss how to send the Reporter field from Jira to Salesforce without value mapping of Jira Id and Salesforce ID. For more information about Value mapping , please check this documentation, [Configuring Entity Mappings and Field Mappings](https://appfire.atlassian.net/wiki/spaces/CSFJIRA/pages/470754325/Configuring+Entity+Mappings+and+Field+Mappings).

This came to be because value mapping of 100+ reporters(and Assignee) is not scalable.

This can be used for any Jira ID field like (Assignee). Or any field that is sent as an ID .

## Answer

### 1. Create a Jira Custom Field

First let's create a Text field (single line)

Image — asset pipeline pending  
Jira custom field creation dialog with Text (single line) field type selected.

### 2. Salesforce Custom Field

Then create a custom field in Salesforce (Any text field will do). I will use the object "Case" as example.

- Click the **Cog** icon > **Setup** > **Object Manager** > on the **Quick find box** type "Case".
- Select **Field & Relationships**.
- Click **New** just beside the Quick find box.
- In the next windows, select the **Text** option and click **Next** on the top right.

  Image — asset pipeline pending  
  Salesforce custom field type selection dialog with Text option highlighted.
- Name the new field (on this example I called it RichTextField2) and the length of the field (i selected 255 as example, it could be lower). Click **Next**.

Image — asset pipeline pending  
Salesforce custom field details form with field name and character length inputs.

- Then, Establish the Field-level security (for this, click the **Visible** box , which will select all the profiles). Click **Next**.
- Add the field to the Layout. By default, it will be added to all the Case layouts. Click **Save**.

### 3.- Binding

- Bind those two fields bidirectionally (this can be changed based on the use case). For that you need to go to **Apps** > **Salesforce** > **Bindings**.

More information about entity mapping can be in [Configuring Entity Mappings and Field Mappings](https://appfire.atlassian.net/wiki/spaces/CSFJIRA/pages/470754325/Configuring+Entity+Mappings+and+Field+Mappings).

Image — asset pipeline pending  
Entity mapping configuration for Connector for Salesforce and Jira (Cloud) field binding.

### 4.- Automation Rule

Create an Automation Rule

Image — asset pipeline pending  
Jira Automation Rule dialog for syncing reporter or assignee name to Salesforce.

This rule is going to be executed every time the Reporter changes.

On the custom field we use the smart value - {{reporter.displayName}} - To translate the reporter ID to a name.

### 5.- How it looks

This is the Jira Reporter Field :

Image — asset pipeline pending  
Jira Reporter field showing assignee name.

This is the Jira Custom Reporter field:

Image — asset pipeline pending  
Jira custom field labeled Reporter with the connector's field format.

And the Salesforce text field will look like this:

Image — asset pipeline pending  
Salesforce text field displaying synced Jira reporter or assignee name.

### 6.- Using the Assignee field instead of the Reporter field.

The same automation can be used with the Assignee field. Instead of using the **{{reporter.displayName}}** we use the **{{assignee.displayName}}.**