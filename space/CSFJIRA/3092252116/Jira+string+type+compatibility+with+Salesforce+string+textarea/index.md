# Jira string type compatibility with Salesforce string textarea

## Summary

You can get Salesforce HTML formatted fields translated to Jira text area fields starting with release versions 2.36.17 of Connector for Salesforce and Jira.

## Environment

- [Supported Jira version](https://confluence.atlassian.com/support/atlassian-support-end-of-life-policy-201851003.html)

## Resolution

### Prerequisites

- Using Connector for Salesforce and [supported Jira version](https://confluence.atlassian.com/support/atlassian-support-end-of-life-policy-201851003.html).
- Using a Salesforce field with **Text Area (Rich)** type  
  For instructions check Salesforce documentation [Create custom Rich Text Fields for your Object](https://help.salesforce.com/s/articleView?id=ind.doc_gen_create_custom_rich_text_fields_in_your_object.htm&type=5).

  Image — asset pipeline pending  
  Salesforce field configuration showing Text Area (Rich) type selection for custom fields.
- Using Jira field with **Paragraph** type

  Image — asset pipeline pending  
  Jira custom fields dropdown with Paragraph type field selected.

### **Steps:**

1. Set the renderer of this particular Jira field to **Wiki Style Renderer**

   1. First select the **Field Configurations** as illustrated below then navigate to **Settings** area. Click **Issues**.

      Image — asset pipeline pending  
      Jira Settings navigation with Field Configurations and Issues options visible.
   2. Set the renderer to **Wiki Style Renderer.**Optionally, refer to Atlassian’s [guide](https://support.atlassian.com/jira-cloud-administration/docs/specify-field-behavior/?__hstc=72543820.4e76311f874131a99198a462418b615c.1678085111437.1678938561256.1678943188858.44&__hssc=72543820.27.1678943188858&__hsfp=3075603085) on setting the renderer for a particular field.

      Image — asset pipeline pending  
      Field renderer options in Jira settings with Wiki Style Renderer selected.
2. Configure the field mapping.  
   ⚠️ Salesforce field with **Text Area (Rich)**  type will be labeled differently, as compared to the general **Text Area** type…

   Image — asset pipeline pending  
   Connector for Salesforce and Jira field mapping showing Text Area (Rich) field configuration.

### Known Limitations

List of common differences in the transition output between **Salesforce’s HTML** and **Jira’s Wiki Marku**

- Images are not rendered
- Code blocks are not rendered