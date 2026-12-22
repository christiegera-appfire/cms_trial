# Create a pivot table with Native Table Enhancer [Beta] macro

## Overview

The Native Table Enhancer macro lets you transform table data into an interactive pivot table view. Use Pivot to summarize table data by row, organize values into columns, and calculate aggregated results. You can analyze data in pivot view without changing the original table data.

- Switch between views - Use the **Table** and **Pivot** views to switch between the table data and the pivot view.
- Keep your source data untouched- The pivot is a view. Your table data stays exactly as it is.
- Build one view, share it with everyone-Save the pivot configuration once, and every viewer sees the same summary.

## **Before you begin**

Add the Native Table Enhancer macro to your page and import the table data you want to summarize, or edit an existing Native Table Enhancer macro that contains the table data you want to summarize.

- To configure the macro for the required data source, refer to the [Native Table Enhancer macro](/cms_trial/space/TBL/3520037211/Native+Table+Enhancer+%5BBeta%5D+macro/).
- To set up macro features, refer to [Set up the Native Table Enhancer macro features](/cms_trial/space/TBL/3568173057/Set+up+the+Native+Table+Enhancer+%5BBeta%5D+macro+features/).

## Navigate to pivot view

You need edit permissions to access the setup mode.

- Add and configure a Native Table Enhancer macro or edit an existing macro. For example, edit an existing macro containing the table data to enter setup mode.

  Image — asset pipeline pending  
  NTE\_edit.png

- In setup mode, click **Table tools**.

  Image — asset pipeline pending  
  NTE\_Table tools.png

- The **Table tools** panel opens. Turn on the **Pivot view** toggle.
- Once **Pivot view** is enabled, you will see both **Table** and **Pivot** buttons in the interactive preview. To create a pivot table, click **Pivot**.

  Image — asset pipeline pending  
  NTE\_click Pivot view.png

## **Create a pivot table**

The pivot view displays the pivot fields and an empty preview. Pivot uses the table settings configured for search, sort, rename heading, visible columns, calculated columns, and total row.

**Limitation**: The pivot view uses the table view settings but does not support all of them. The following are not available in the pivot view: Download button, column filters, column grouping, pagination, and row numbers.

**With Pivot, you can**:

- Spread values across columns
- Calculate values
- See totals automatically

To create a view, configure the pivot fields: **Rows**, **Columns (optional)**, **Values**, and **Calculate values as**.

Image — asset pipeline pending  
NTE\_Pivot.png

### **Pivot fields**

| **Field** | **Required** | **Description** |
| --- | --- | --- |
| Rows | Yes | The fields that set the pivot rows. The values of each field are listed vertically.  You can select more than one field. |
| Columns | Optional | The fields whose unique values become column headers. The macro supports fields with only 100 or fewer unique values. |
| Values | Yes | The numeric or string field to calculate values for each cell across columns. You can select one or more numeric or string fields. |
| Calculate values as | Yes | Calculation type to calculate table values. Defaults to **Sum** for numeric fields and **Count** for string fields. |

- **Rows**: Select one or more fields to set table rows.

  - From the Rows dropdown, select one or more fields; they appear in the table in the order you select. For example, select *Category* and *Subcategory.*

    Image — asset pipeline pending  
    NTE\_select rows.png

- **Columns**: This is optional. Unique values of the chosen field become column headers and create a two-dimensional matrix.

  - For example, select *Region,* so each region appears as its own column.

    Image — asset pipeline pending  
    NTE\_select column.png

**Too many unique column values**

- A Columns field with more than 100 unique values triggers an error. For example, you will see a message: “Product Name has 230 different values. Choose a Columns field with 100 or fewer.”

  Image — asset pipeline pending  
  NTE\_error message for 100 values.png
- To continue, select a Columns field with 100 or fewer values, such as Region, or leave the Columns field empty if a two-dimensional matrix is not needed.

- **Values**: Select one or more fields you want to summarize. For example, **Units Sold (90 Days) and Unit Price ($)**.

  - Review the pivot table:

    - Once you select the **Values** field, the pivot shows the summarized value across each column and in the **Total** column. Also, if you have already configured a total row for the table, the pivot view will show the total row.
    - For numeric fields, the pivot displays **Sum by default**, and for string fields, it displays **Count**.
    - Every pivot includes a **Total** column.
    - If a row and column combination has no value, the pivot displays a dash (▢).

The example shows, in each region, how many units were sold and the total unit price for each subcategory.

Image — asset pipeline pending  
NTE\_select multiple values.png

- Once you choose a column under any pivot field, it becomes unavailable for selection in other fields.

  - For example, the column names chosen for **Rows** get disabled under the **Columns** field dropdown.

    Image — asset pipeline pending  
    NTE\_column disabled.png
- If a row has no value for the chosen Values field, then the pivot does not display that row, and the macro shows a warning message, for example, “*1 row with no Units Sold (90 Days) value was left out”*.

  Image — asset pipeline pending  
  NTE\_Pivot\_with row left out message.png

- **Calculate values as**: Apply built-in aggregation functions to numeric and string fields.

  - The **Calculate values as** field is enabled only after you select the **Values** field. Choose how to calculate the table values.
  - You can use the calculation types Sum, Average, Count, Distinct count, Minimum, and Maximum for summarizing values across columns.

    - For numeric field types, **Calculate values as** field default value is **Sum**. All calculation types are applicable to numeric field types.
    - For string field types, **Calculate values as** fielddefault value is **Count**. For string types, only Count and Distinct count are applicable.

      Image — asset pipeline pending  
      NTE\_Pivot\_calculation type.png

Click **Reset** to clear all the pivot field selections and move back to empty preview.

- **Save pivot**: The pivot view configured in macro setup mode is saved as the default. Click **Save** to apply your pivot configuration.

## **Pivot view in page view mode**

- By default, the macro always loads the table view in page view mode.
- The pivot configured in macro setup mode is saved as the default for every refresh of the Confluence page.
- You can modify the pivot view as required in page view mode, but you cannot save changes.
- After you save the macro, the configured table appears on the Confluence page in edit mode. The macro does not show the applied feature configurations in edit mode, and the native table is displayed as is.

  Image — asset pipeline pending  
  NTE\_Page edit mode.png
- **Publish** the page. To see the pivot view, click **Pivot**.

  - Every viewer sees the same pivot view in page view mode. To analyze data, viewers can create different pivot views, but you cannot save them because the pivot configured in macro setup mode remains as the default.

    Image — asset pipeline pending  
    NTE\_Page view mode.png

To view the pivot in full-screen view, click **Full screen** in page view mode. You can interact with your data, but you cannot save changes while in full-screen view. To exit the **Full screen** view, click **Close**.

Image — asset pipeline pending  
NTE\_pivot\_full screen.png

## Disable the pivot view

- If you do not want to show the configured pivot view to viewers, then edit the macro and navigate to **Table** > **Table tools.**
- Turn off the **Pivot view** toggle and click **Save**. When you disable the **Pivot view**, the macro hides and saves the view. When you enable **Pivot view** again, the macro displays the saved pivot view.

  Image — asset pipeline pending  
  NTE\_disbale pivot view.png

## Reset pivot and disable pivot view

- If you want to delete the saved pivot configuration, click **Reset**.

  Image — asset pipeline pending  
  NTE\_pivot\_click Reset.png
- Go to **Table** > **Table tools**. Turn off the **Pivot view** toggle and click **Save**.

  Image — asset pipeline pending  
  NTE\_turnoff\_pivot.png