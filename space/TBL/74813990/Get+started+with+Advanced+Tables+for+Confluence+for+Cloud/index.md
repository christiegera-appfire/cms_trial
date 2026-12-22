# Get started with Advanced Tables for Confluence for Cloud

**Connect End of Support**: Atlassian has [announced](https://www.atlassian.com/blog/developer/announcing-connect-end-of-support-timeline-and-next-steps) the end of support for the Connect framework in late 2026.

- At Appfire, we are committed to maintaining the highest standards of security, reliability, and performance across our solutions.
- As part of this commitment, the **Advanced Tables for Confluence** cloud app has been developed and deployed on **Atlassian Forge**, Atlassian’s most advanced cloud development platform. For more information, refer to [Upgrade the Advanced Tables for Confluence app to Forge Remote](/cms_trial/space/TBL/3683352651/Upgrade+the+Advanced+Tables+for+Confluence+app+to+Forge+Remote/).
- The Advanced Tables for Confluence app on Forge Remote now **offers an improved macro editor experience**.
- The **Connect version** of Advanced Tables for Confluence is out of date and will no longer receive updates. **Contact your Confluence administrator** to **update** the app.
- Contact our [support team](https://appf.re/support) if you have any questions.

**Why Forge Remote?**

- Moving to Forge ensures that your data is protected within Atlassian’s trusted infrastructure, leveraging its built-in security, compliance, and scalability capabilities.
- This advancement represents our ongoing dedication to delivering solutions that meet Level 3 (Forge) and Level 4 (Runs on Atlassian – RoA) technical and security standards.
- By embracing Forge, Appfire continues to deliver on its promise to offer secure, enterprise-grade apps that evolve with Atlassian’s platform, giving you confidence that your workflows are supported by the strongest foundation available.

## Communicate information that matters — with tables built for limitless potential.

Advanced Tables for Confluence extends Confluence's native table capabilities with a set of powerful macros — letting you import, display, and manage data as structured, customizable tables.

Whatever your data source — CSV files, Excel spreadsheets, JSON data, page attachments, or native Confluence tables — Advanced Tables has the right macro for you.

Additionally, the Advanced Table Viewer and Native Table Enhancer macros bring Atlassian Rovo integration — turning your table data into instant AI-driven insights, all within Confluence.

---

## Get started with a real use case

## Transform your Excel data into an interactive Confluence report

Get started with the Advanced Tables for Confluence app by completing this quick 12-step walkthrough of the Advanced Table Viewer macro.

### 🚀 What will you do?

In this 12-step walkthrough, you will configure the Advanced Table Viewer macro to import sample Excel data and apply real-time filtering, grouping, and column calculations.

### 📌 Prerequisites and sample file

- Install the latest version of the Advanced Tables for Confluence app on your cloud instance.
- ⬇️ **Download** and save the Employee\_Directory.xlsx sample file to your desktop before beginning. ▢

### 🔢 Step-by-step walkthrough

⏱️ 6–8 minutes

#### 🔹 **Insert macro and connect data source**

1. **Insert the macro**: Type `/Advanced Table Viewer` in the Confluence page editor and press **Enter**.

   Image — asset pipeline pending  
   Insert ATV macro.png
2. **Connect Data Source:** On the initial macro setup screen, click **Connect Data Source**.

   Image — asset pipeline pending  
   Connect Data Source.png
3. **Select Data Connector:** From the *Select data connector* dropdown, select **Excel**.

   Image — asset pipeline pending  
   Select data connector as Excel.png
4. **Upload sample Excel file:** Click **Browse** and select `Employee_Directory.xlsx` from your computer, and upload it.

   Image — asset pipeline pending  
   Browse and select Excel file.png
5. **Save the changes**:The macro will automatically display the first sheet name (`Employees`) and its columns. Click **Save** to enter setup mode.

   Image — asset pipeline pending  
   ATV\_macro displays sheet name and columns.png

#### 🔸 **Macro setup mode: Customize filters, grouping, and calculations**

1. **Enable and set column filter**: In the right panel, enable **Column filtering** (▢ ) and then enable **Column filters**.For the **Status** column, select the *dropdown* filter.

   Image — asset pipeline pending  
   ATV\_macro\_Column filters.png
2. **Enable Column Grouping:**  In the right panel, enable **Grouping**.
3. **Group by Department**: Hover over the **Department** column header and click the grouping icon you see on the **Department** column header to group by this column.

   Image — asset pipeline pending  
   ATV\_grouping.png
4. **Configure group calculation:** In the **Salary ($)** column header, click **Edit Column** (▢ ) and select **Edit group calculation**.

   Image — asset pipeline pending  
   ATV\_Edit group calculation.png
5. **Select** **Sum-up type**: Select the **Sum** checkbox and click **Save**.

   Image — asset pipeline pending  
   Edit group calculation\_Sum.png
6. **Save the macro**: The macro displays the Sum of salaries at each department level. To save the macro configuration, click **Save**.

   Image — asset pipeline pending  
   ATV\_Department column grouped.png
7. **Publish**: Click **Publish (**or **Update)** to save the page.

   Image — asset pipeline pending  
   ATV\_page view mode.png

#### ✅ Outcome: Publish and analyze table data

Your Confluence page now features an interactive employee directory table where you can expand/collapse departments to view grouped salary totals and quickly filter records by employee status.

Image — asset pipeline pending  
Analyze table data in Confluence page.gif

## 📚 **What’s next?**

- To import Excel data using other data source types such as Attachment or URL, refer to [Configure Excel data source in Advanced Table Viewer macro](/cms_trial/space/TBL/3122888898/Configure+Excel+data+source+in+Advanced+Table+Viewer+macro/).
- To analyze your table data using Atlassian Rovo, refer to [Analyze Advanced Table Viewer data with Atlassian Rovo](/cms_trial/space/TBL/3429499007/Analyze+Advanced+Table+Viewer+data+with+Atlassian+Rovo/).

### **Quick-start videos**

Get onboarded quickly — watch the [quick-start videos](/cms_trial/space/TBL/3647963421/Quick+start+guide+to+Advanced+Tables+for+Confluence/) for Advanced Tables for Confluence macros.

### Migrate to cloud

Are you planning to migrate from Data Center to cloud? Refer to the [Migration guide](/cms_trial/space/TBL/3131703327/Migrate+to+cloud/).

### Use cases

Refer to macro-specific [Use cases](/cms_trial/space/TBL/74814716/Use+cases+-+cloud/) to take full advantage of the app's capabilities.

Advanced Tables for Confluence - Data Center documentation has moved to a dedicated space. Visit [Advanced Tables for Confluence - Data Center.](https://appfire.atlassian.net/wiki/spaces/atdc)