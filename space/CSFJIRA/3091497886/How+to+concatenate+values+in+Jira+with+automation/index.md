# How to concatenate values in Jira with automation

## Issue

When Salesforce pushes an update to Jira, the field value gets overwritten instead of concatenated.

For example, the Jira *Account Name* field is mapped with the *Salesforce Account* field. Whenever the value changes in Salesforce, it overwrites the value in Jira. This makes you unable to determine the previous account name without checking the Jira issue history.

The proposed solution is to concatenate the values that changed in the *Account Name* field into another Jira text field.

## Before you start

Make sure that:

- You have mapped the required fields correctly. This solution allows mapping a Salesforce text field (for example *Account name*) to a Jira text field.
- You have created a new Jira text field to store the concatenated value. In this example, this custom field ID is 10155, and the field name is Concatenate *Account name* from Salesforce

## Instructions

1. In Jira, navigate to **Settings > System > Global automation.**
2. Click **Create rule with AI**.
3. Add the **Field value change** trigger.   
   Edit the rule for this case:

   - **Fields to monitor for changes**, select **Account name**
   - For **Change type**, select **Any changes to the field value**
   - **For**, select **Edit issue** and **Create issue**
   - Image — asset pipeline pending  
     Jira automation rule action menu selecting Edit issue and Create issue options.
4. Add a **User condition** to ensure the **Salesforce & Jira Cloud Connector** user triggered the event.

   - For **User**, select **User who triggered the event**
   - For **Check to perform**, select **is**
   - For **Criteria**, select **Salesforce & Jira Cloud Connector**

     Image — asset pipeline pending  
     Jira automation rule criteria selector with Salesforce and Jira Cloud Connector option.
5. Implement **IF ELSE** blocks to cover different conditions:

   - IF   
      `{{fieldChange.fromString}}` equals Empty   
     AND   
     `{{issue.customfield_10155}}` equals Empty

     Image — asset pipeline pending  
     Jira automation condition using fieldChange and issue custom field variables.

     - THEN: Set the **Concatenate Account name from Salesforce** field with `{{fieldChange.toString}}` value.

       Image — asset pipeline pending  
       Jira automation action to set Concatenate Account name field with fieldChange value.
   - Set **ELSE IF** block:  
     `{{fieldChange.fromString}}` does not equal EMPTY  
      AND  
      `{{issue.customfield_10155}}` equals EMPTY

     Image — asset pipeline pending  
     Jira automation ELSE IF condition block with field change and custom field comparisons.

     - THEN: Edit **Concatenate Account name** from Salesforce field with `{{fieldChange.fromString}}`, and `{{fieldChange.toString}}` value

       Image — asset pipeline pending  
       Jira automation THEN action editing concatenated account name field.
   - **ELSE IF**:   
     `{{fieldChange.toString}}` does not equal EMPTY   
     AND   
     `{{issue.customfield_10155}}` does not equal EMPTY   
     AND   
     `{{issue.customfield_10155}}` does not contain `{{fieldChange.toString}`

     Image — asset pipeline pending  
     Jira automation ELSE IF condition for multiple field value checks.

     - THEN: **Edit Concatenate Account name** from Salesforce field with `{{issue.customfield_10155.trim()}}`, and `{{fieldChange.toString}}` value.

       Image — asset pipeline pending  
       Jira automation THEN action concatenating account name with trim function.
   - **ELSE IF**:   
     `{{fieldChange.fromString}}` equals EMPTY   
     AND   
     `{{issue.customfield_10155}}` does not equal EMPTY   
     AND   
     `{{issue.customfield_10155}}` does not contain `{{fieldChange.toString}}`

     Image — asset pipeline pending  
     Jira automation ELSE IF condition checking empty and non-empty field values.

     1. **THEN**: Edit Concatenate Account name from Salesforce field with {{issue.customfield\_10155.trim()}}, {{fieldChange.toString}} value.

        Image — asset pipeline pending  
        Jira automation THEN action concatenating account name and change value.

### **Automation overview**

Image — asset pipeline pending  
Full Jira automation rule overview with multiple condition and action blocks.

**Why four conditions?**

**First condition:**

- Only copies the new value of the *Account name* field to the *Concatenate Account name from Salesforce* field if the *Account name* previous value is NULL and the *Concatenate Account name from Salesforce* field is empty.
- This covers when the Concatenate *Account name* from the S*alesforce field and Account name* field is just implemented in Jira.

**Second condition:**

- Copies the previous and new values in the *Account name* field to the *Concatenate Account name from Salesforce* field.
- This ensures the previous and new values are recorded when the *Concatenate Account name from Salesforce* field is implemented.

**Third condition:**

- Copies the new value of the *Account Name* field, and makes sure the new value is not NULL and does not duplicate the value in the *Concatenate Account name from Salesforce* field.
- This ensures that the new value of the *Account name* field is appended behind the existing value in the *Concatenate Account name from Salesforce* field and does not have a duplicate value.

**Fourth condition:**

- Copies the new value of the *Account Name* field, and makes sure the new value does not duplicate the value in the *Concatenate Account name from Salesforce* field.
- This is to ensure the new value of the *Account Name* field is appended behind the existing value in the *Concatenate Account name from Salesforce* field and has no duplicate value. It also triggers this when the *Account Name* field was previously empty.