# How to map and use a Jira Checkbox (array<option>) field

## Overview

When connecting Jira Checkbox fields with Salesforce, you have two options:

1. Use text values that match exactly (the field is case-sensitive)
2. Set up value mapping to translate between systems. To learn more, see [Value mapping](/cms_trial/space/CSFJIRA/1854180614/Configure+entity%2C+field%2C+and+value+mappings/).

## Compatibility

Jira Checkbox field is an `array<option>` type for the Connector.

Image — asset pipeline pending  
Jira Checkbox field type labeled as array option type for Connector for Salesforce and Jira (Cloud).

Here are the values of a sample Checkbox:

Image — asset pipeline pending  
Sample Jira Checkbox field values displayed as a list or table.

You can synchronize Jira Checkbox fields (`array<option>` type) with these Salesforce field types:

| Salesforce field type | Compatibility notes |
| --- | --- |
| String, text area | < Inbound: format sensitive  > Outband: fully compatible |
| Rich text area | < Inbound: format sensitive  > Outband: fully compatible |
| Picklist | < Inbound: format sensitive  > Outband: not supported |
| Multi-picklist | < Inbound: format sensitive  > Outband: format sensitive |

Other Salesforce field types are not compatible, as stated in the compatibility matrix [Jira Field Type to Salesforce Field Type compatibility](https://appfire.atlassian.net/wiki/x/fYK9Wg).

Remember that the Checkbox field is case-sensitive.

One easy way to understand how the field behaves is to push the field to Salesforce. The text field will get the correct values from the checkbox:

**Jira:**

Image — asset pipeline pending  
Jira Checkbox field mapping format for Connector for Salesforce and Jira (Cloud).

**Salesforce:**

Image — asset pipeline pending  
Salesforce Checkbox field mapping format for Connector for Salesforce and Jira (Cloud).

### Using value mapping

You can translate values between Jira and Salesforce using the value mapping feature. To learn more, see [Value mapping](/cms_trial/space/CSFJIRA/1854180614/Configure+entity%2C+field%2C+and+value+mappings/).

#### Example

Map Jira value "1" to appear as checkbox "one" in Salesforce

Image — asset pipeline pending  
Connector for Salesforce and Jira (Cloud) field mapping example converting Jira value 1 to Salesforce checkbox one.

As observed, the values sent to Salesforce receive a semicolon (;). If those values are mapped in that manner, the checkbox will receive the values one and two.

**Mapping**

Image — asset pipeline pending  
Connector for Salesforce and Jira mapping configuration showing Jira checkbox field options.

Jira Field

Image — asset pipeline pending  
Jira checkbox field display showing available options.