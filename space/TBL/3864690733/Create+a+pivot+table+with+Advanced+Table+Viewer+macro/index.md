# Create a pivot table with Advanced Table Viewer macro

## Overview

The Advanced Table Viewer macro lets you transform table data into an interactive pivot table view. Use Pivot to summarize table data by row, organize values into columns, and calculate aggregated results. You can analyze data in pivot view without changing the original table data.

- Switch between views - Use the **Table** and **Pivot** views to switch between the table data and the pivot view.
- Keep your source data untouched- The pivot is a view. Your CSV, Excel file, or other data source stays exactly as it is.
- Build one view, share it with everyone-Save the pivot configuration once, and every viewer sees the same summary.

## **Before you begin**

Add the Advanced Table Viewer macro to your page and import the table data you want to summarize, or edit an existing Advanced Table Viewer macro that contains the table data you want to summarize.

- To configure the macro for the required data source, refer to the [Advanced Table Viewer macro](/cms_trial/space/TBL/1531117698/Advanced+Table+Viewer+macro/).
- To set up macro features, refer to [Set up the Advanced Table Viewer macro features](/cms_trial/space/TBL/1765147138/Set+up+the+Advanced+Table+Viewer+macro+features/).

## Navigate to pivot view

You need edit permissions to access the setup mode.

- Add and configure an Advanced Table Viewer macro or edit an existing macro. For example, edit an existing macro containing the table data from an Excel data source to enter setup mode. Refer to [Configure Excel data source in Advanced Table Viewer macro](/cms_trial/space/TBL/3122888898/Configure+Excel+data+source+in+Advanced+Table+Viewer+macro/).

  ![ATV macro_edit.png](/cms_trial/assets/67c2cfa5-d420-4b5f-8db5-a86bd2da2fd4.png)

- In setup mode, click **Table tools**.

  ![ATV macro_Table tools.png](/cms_trial/assets/271437da-e10b-47dd-97a4-1fd4a166a3a2.png)

- The **Table tools** panel opens. Turn on the **Pivot view** toggle.
- Once **Pivot view** is enabled, you will see both **Table** and **Pivot** buttons in the interactive preview. To create a pivot table, click **Pivot**.

  ![ATV macro_Pivot enabled.png](/cms_trial/assets/6368a374-8535-4db1-9bcb-8005bf55c9ce.png)

## **Create a pivot table**

The pivot view displays the pivot fields and an empty preview. Pivot uses the table settings configured for search, sort, rename heading, visible columns, calculated columns, and total row.

**Limitation**: The pivot view uses the table view settings but does not support all of them. The following are not available in the pivot view: Download button, column filters, column grouping, pagination, and row numbers.

**With Pivot, you can**:

- Spread values across columns
- Calculate values
- See totals automatically

To create a view, configure the pivot fields: **Rows**, **Columns (optional)**, **Values**, and **Calculate values as**.

![ATV_macro_pivot view_empty state.png](/cms_trial/assets/1de4181d-bb56-4885-be98-ebbe1e64ee58.png)

### **Pivot fields**

| **Field** | **Required** | **Description** |
| --- | --- | --- |
| Rows | Yes | The fields that set the pivot rows. The values of each field are listed vertically.  You can select more than one field. |
| Columns | Optional | The fields whose unique values become column headers. The macro supports fields with only 100 or fewer unique values. |
| Values | Yes | The numeric or string field to calculate values for each cell across columns. You can select one or more numeric or string fields. |
| Calculate values as | Yes | Calculation type to calculate table values. Defaults to **Sum** for numeric fields and **Count** for string fields. |

- **Rows**: Select one or more fields to set table rows.

  - From the Rows dropdown, select one or more fields; they appear in the table in the order you select. For example, select *Category* and *Subcategory.*

    ![ATV macro_Pivot_select rows.png](/cms_trial/assets/3d17cb8f-45ec-4ebf-a6d8-88e2dbe1bb37.png)

- **Columns**: This is optional. Unique values of the chosen field become column headers and create a two-dimensional matrix.

  - For example, select *Region,* so each region appears as its own column.

    ![ATV macro_Pivot_select columns.png](/cms_trial/assets/93796657-1185-4212-ad09-dfa019afa26d.png)

**Too many unique column values**

- A Columns field with more than 100 unique values triggers an error. For example, you will see a message: “Product Name has 230 different values. Choose a Columns field with 100 or fewer.”

  ![ATV_macro_error.png](/cms_trial/assets/b520ef9e-2401-453e-a303-b14f5464c548.png)
- To continue, select a Columns field with 100 or fewer values, such as Region, or leave the Columns field empty if a two-dimensional matrix is not needed.

- **Values**: Select one or more fields you want to summarize. For example, **Units Sold (90 Days) and Unit Price ($)**.

  - Review the pivot table:

    - Once you select the **Values** field, the pivot shows the summarized value across each column and in the **Total** column. Also, if you have already configured a total row for the table, the pivot view will show the total row.
    - For numeric fields, the pivot displays **Sum by default**, and for string fields, it displays **Count**.
    - Every pivot includes a **Total** column.
    - If a row and column combination has no value, the pivot displays a dash (▢).

The example shows, in each region, how many units were sold and the total unit price for each subcategory.

![ATV_macro_select multiple values.png](/cms_trial/assets/32b18285-40d1-472a-834e-0a90f07ddf34.png)

- Once you choose a column under any pivot field, it becomes unavailable for selection in other fields.

  - For example, the column names chosen for **Rows** get disabled under the **Columns** field dropdown.

    ![Pivot view_columns disabled.png](/cms_trial/assets/e728d084-282f-4e4a-9e91-c59a3065710f.png)
- If a row has no value for the chosen Values field, then the pivot does not display that row, and the macro shows a warning message, for example, “*1 row with no Units Sold (90 Days) value was left out”*.

  ![ATV_Pivot_with row left out message.png](/cms_trial/assets/4db73c80-3912-4d17-b117-a775ef9c429f.png)

- **Calculate values as**: Apply built-in aggregation functions to numeric and string fields.

  - The **Calculate values as** field is enabled only after you select the **Values** field. Choose how to calculate the table values.
  - You can use the calculation types Sum, Average, Count, Distinct count, Minimum, and Maximum for summarizing values across columns.

    - For numeric field types, by default, **Calculate values as** field is set to **Sum**. All calculation types are applicable to numeric field types.
    - For string field types, by default, **Calculate values as** fieldis set to **Count**. For string types, only Count and Distinct count are applicable.

      ![ATV macro_pivot_calculation type.png](/cms_trial/assets/ff74c7b7-9ff1-4a62-88b4-672be2558eab.png)

Click **Reset** to clear all the pivot field selections and move back to empty preview.

- **Save pivot**: The pivot view configured in macro setup mode is saved as the default. Click **Save** to apply your pivot configuration.

## **Pivot view in page view and edit mode**

- By default, the macro always loads the table view in page view and edit mode.
- The pivot configured in macro setup mode is saved as the default for every refresh of the Confluence page.
- You can modify the pivot view as required in page edit and view mode, but you cannot save changes.
- After you save the macro, the configured table appears on the Confluence page in edit mode. To see the pivot view, click **Pivot**.

  ![Pivot_page edit mode.png](/cms_trial/assets/a152b465-ff18-4259-9eff-4d12e6c8c2d6.png)

- **Publish** the page. To see the pivot view, click **Pivot**

  - Every viewer sees the same pivot view in page view mode. To analyze data, viewers can create different pivot views, but you cannot save these views since the pivot configured in macro setup mode remains as the default.

    ![ATV_page view mode_pivot view.png](/cms_trial/assets/a1c4a7ff-4790-49ff-a1b6-e54d6edc75e8.png)

To view the pivot in full-screen view, click **Full screen** in page view mode. You can interact with your data, but you cannot save changes while in full-screen view. To exit the **Full screen** view, click **Close**.

![Pivot_full screen view.png](/cms_trial/assets/835f8b4a-4bb9-4ac4-b49d-52b4cf838872.png)

## Disable the pivot view

- If you do not want to show the configured pivot view to viewers, then edit the macro and navigate to **Table** > **Table tools.**
- Turn off the **Pivot view** toggle and click **Save**. When you disable the **Pivot view**, the macro hides and saves the view. When you enable **Pivot view** again, the macro displays the saved pivot view.

![Pivot view_turn off.png](/cms_trial/assets/1b9194c4-4ce4-4432-9e34-e21632353ded.png)

## Reset pivot and disable pivot view

- If you want to delete the saved pivot configuration, click **Reset**.

  ![Pivot_reset.png](/cms_trial/assets/21c742f2-6588-403a-8023-1296d699d92b.png)
- Go to **Table** > **Table tools**. Turn off the **Pivot view** toggle and click **Save**.

  ![Turn off Pivot view.png](/cms_trial/assets/52a35ca7-72e5-4e61-b5bb-0eae340d465d.png)