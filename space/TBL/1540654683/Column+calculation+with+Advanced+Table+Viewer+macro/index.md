# Column calculation with Advanced Table Viewer macro

The Advanced Table Viewer macro enables you to perform simple and conditional column calculations and display summarized values at each column level.

## **Column calculation**

The **Column calculation** feature supports the following calculation types: **Sum**, **Average**, **Minimum**, **Maximum**, **Count**, and **Distinct**. You can configure the Sum-up type for each column independently.

- You can configure column calculations only in macro setup mode and cannot change them in Confluence page view and edit mode.
- You can summarize specific rows with conditions (**SUMIF** and **COUNTIF**).
- - For **Sum** and **Count,** the macro provides **conditional calculations** to summarize only the values in rows that match the condition. This works like SUMIF and COUNTIF in spreadsheets. The condition can use any column in the table, not only the column you are calculating.
- The macro adds a summarized row below the table header.
- The macro displays the configured Sum-up values in the Confluence page view and edit mode.

  Image — asset pipeline pending  
  Edit column calculation dialog showing the available Sum-up types for the Story Points column.

## Manage column calculations

[Unmapped macro: refined-tab — no content to fall back on]

You can perform the following column calculations

| **Type** | **Description** | **Column type** | **Indicator on the Confluence page** |
| --- | --- | --- | --- |
| None | Disables the Sum-up calculation - no value is displayed for the column | Any | Not applicable |
| Sum | Calculates the total of all values in the column | Numeric | Total of all values: **Sum** |
| Add a condition to sum only the values in rows that match the condition. | Numeric | Total of values with an applied condition: **SUMIF** |
| Average | Calculates the average of all values in the column | Numeric | **Avg** |
| Minimum | Returns the lowest numerical value in the column | Numeric | **Min** |
| Maximum | Returns the highest numerical value in the column | Numeric | **Max** |
| Count | Counts the total number of non-empty cells in the column. | Numeric, String, Date | Count of non-empty cells: Cnt |
| Add a condition to count only the rows that match the condition. | Numeric, String, Date | Count of non-empty cells with an applied condition: **COUNTIF** |
| Distinct | Counts unique values only, ignoring duplicates and empty cells | Numeric, String, Date | Disct |

[Unmapped macro: refined-tab — no content to fall back on]

You need edit permissions to access the macro setup mode.

1. To configure **column calculation**, edit the macro to open the setup mode. Refer to [Set up the Advanced Table Viewer macro features](/cms_trial/space/TBL/1765147138/Set+up+the+Advanced+Table+Viewer+macro+features/). Each column in the table has an *Edit column* ( ▢) option.
2. To set up the column calculation for any column, navigate to **Edit column** > **Edit column calculation**. For example, for the **Story Points** column, click **Edit column calculation**.

   Image — asset pipeline pending  
   To setup column calculation, click Edit column calculation
3. The *Edit column calculation* dialog opens. Select the required Sum-up type, and click **Save**. For example, for the **Story Points** column, the Sum-up type is set to **Sum**.

   Image — asset pipeline pending  
   Edit column calculation dialog with Sum selected for the Story Points column.

- For the String and Date column types, the *Edit* *column calculation* dialog displays *None*, *Count*, and *Distinct*.

  Image — asset pipeline pending  
  Edit column calculation dialog for string and date type

1. The summarized row appears as the first row below the table header and displays the configured sum-up values. For example: **Issue Key** - Count, **Assignee** - Distinct, **Story Points** - Sum, **Hours Estimated** - Max.

   Image — asset pipeline pending  
   Advanced Table Viewer\_Edit mode\_summarized row
2. Click **Save** and **Publish** the page. You can view the configured summary values in the Confluence page view and edit mode.

   Image — asset pipeline pending  
   Summarized row in Confluence page view mode.

[Unmapped macro: refined-tab — no content to fall back on]

You need edit permissions to access the macro setup mode.

For **Sum** and **Count** calculation types, you can **add a condition** to summarize only the values in rows that match the condition.

**Apply conditional column calculation to numeric columns**

**Example - Sum the budget allocated for work items with status In progress:** In the **Budget Allocated** column, select **Sum** and apply conditional calculation on the **Status** columnforvalue *In progress*. The summarized row shows the total budget allocated for *In progress* work items.

- To configure **column calculation**, edit the macro to open the setup mode. Refer to [Set up the Advanced Table Viewer macro features](/cms_trial/space/TBL/1765147138/Set+up+the+Advanced+Table+Viewer+macro+features/). Each column in the table has an *Edit column* (▢ ) option.

- To set up the column calculation for any numeric column, navigate to **Edit column** > **Edit column calculation**. For example, for the **Budget Allocated** column, click **Edit column calculation**.

  Image — asset pipeline pending  
  Budget Allocated column menu with the Edit column calculation option highlighted.
- The *Edit column calculation* dialog opens. To perform a conditional calculation on the **Budget Allocated** column, select the **Sum-up type** as **Sum**.
- The **Add condition** toggle is off by default, and the macro calculates the total of all values in the column.

  - To add a condition to the **Budget Allocated** column calculation, enable the **Add condition** toggle.

    Image — asset pipeline pending  
    Edit column calculation dialog with Sum selected and the Add condition toggle enabled.
  - When the Sum-up type is set to Sum and **Add condition** is enabled**,** you can sum only the values of rows that match a specific condition.

    - The first dropdown selector lists the table column names.
    - The second dropdown selector lists the conditions available for the column type selected in the first dropdown.
    - The third dropdown selector lists the values for the column selected in the first dropdown. For numeric column types, it displays an input field for numeric column values.
    - For example, the condition for the **Budget Allocated** column sums all **Budget Allocated** column values where the **Status** column value is *In Progress.*
    - To apply the condition, click **Save**.

      Image — asset pipeline pending  
      Conditional Sum settings with Status, equals, and In Progress selected.
    - The macro setup mode displays the sum-up value just below the table header for the **Budget Allocated** column. The sum-up indicator (for example, SUMIF) displays the condition type. Hover over the indicator to view the applied condition.

      Image — asset pipeline pending  
      Budget Allocated column showing the SUMIF indicator and a tooltip describing the applied condition.
    - Click **Save** and then **Publish** the page. You can view the summarized values in the Confluence page view mode.

      Image — asset pipeline pending  
      Advanced Table Viewer\_SUMIF value\_in page view mode

### Apply column calculation to string column type

For the **String** and **Date** column types, the *Edit* *column calculation* dialog displays *None*, *Count*, and *Distinct*.

**Example** - **Count work items with highest priority**:In the **Status** column, use **Count** with a condition on the ***Priority*** *column* where the value is Highest. The summarized row shows how many work items have the highest priority.

1. 1. For the **Status** column, navigate to **Edit column** > **Edit column calculation**.

      Image — asset pipeline pending  
      Status column menu with the Edit column calculation option highlighted.
   2. Select the required Sum-up type; for example, for the **Status** column, select **Count**. The **Add condition** toggle is off by default, and the macro returns the total number of non-empty cells in the column.
   3. To add a condition to the **Status** column calculation, enable the **Add condition** toggle.
   4. In the condition dropdowns, select the column, condition, and value in sequence. For example, select *Priority*, *equals*, and *Highest*.
   5. The applied condition for the **Status** column counts non-empty rows where the **Priority** column value equals *Highest*.
   6. To apply the condition, click **Save**.

      Image — asset pipeline pending  
      Edit column calculation dialog with Count selected and a condition where Priority equals Highest.
   7. The macro setup mode displays the summarized value just below the **Status** column header. The sum-up indicator (for example, COUNTIF) indicates that a condition is applied. Hover over the indicator to view the applied condition.

      Image — asset pipeline pending  
      Status column showing the COUNTIF indicator and a tooltip describing the applied condition.

- Click **Save** and **Publish** the page. You can view the summarized values in the Confluence page view mode.

  Image — asset pipeline pending  
  Advanced Table Viewer table showing the COUNTIF result in the Status column summary row.

[unmapped inline: placeholder]

[Unmapped macro: refined-tab — no content to fall back on]

To disable the configured Sum-up type for any column, navigate to the *Edit column calculation* dialog and select **None**.

For example, to disable the column calculation:

- For the **Status** column, navigate to **Edit column** (▢ ) > **Edit column calculation**. The *Edit column calculation* dialog opens.
- Select **None**, and click **Save**.

  Image — asset pipeline pending  
  Edit column calculation dialog with None selected for the Status column.