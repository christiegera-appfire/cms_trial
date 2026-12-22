# Configure Excel data source in Advanced Table Viewer macro

The Advanced Table Viewer macro lets you import Excel data using the **Excel** data connector. It supports `.xls/.xlsx` Excel file formats up to 10 MB.

You can import Excel data using the following data source types:

- [Upload file](#)
- [Attachment](#)
- [URL](#)

## Watch the video to quickly create your project portfolio health report in Confluence using an Excel data source

---

This page details how to configure the Advanced Table Viewer macro for an Excel data source.

## Insert the macro

Insert the macro in a Confluence page editor using the macro browser or the macro shortcut (/).

Image — asset pipeline pending  
Advanced Table Viewer\_Insert\_macro

## **Connect data source**

- On the initial setup screen, click **Connect Data Source**.

  Image — asset pipeline pending  
  connect datasource
- The *Select* *data source* dialog opens.
- To configure the Excel data connector, select **Excel** from the *Select data connector* dropdown. By default, the CSV data connector is selected.

  Image — asset pipeline pending  
  Advanced Table Viewer \_Select Excel data connector
- For the Excel data connector, choose how you want to provide your Excel data. By default, **Upload file** is selected. Refer to [Configure the Excel data source](#Configure-the-Excel-data-source).

  - **Upload file**: Upload an Excel file from your computer.
  - **Attachment**: Use an Excel file attached to the current Confluence page.
  - **URL**: Provide a direct URL to your Excel file.

## Configure the Excel data source

[Unmapped macro: refined-tab — no content to fall back on]

The **Upload file** option lets you to use an Excel file from your computer.

- Once you select **Upload file,** the macro displays the **Upload a file** field.
- To upload an Excel file, click **Browse**.

  Image — asset pipeline pending  
  ATV\_Excel\_Upload file\_Browse
- Select an Excel file not exceeding 10 MB from your computer.

  Image — asset pipeline pending  
  ATV\_Excel\_Upload\_select file
- Once you choose a file, the macro automatically fetches the first sheet and first table and displays the sheet name and column names:

  - The **Select sheet** displays the list of sheets from the Excel file. By default, it displays the name of the first sheet.
  - To choose a different sheet, click the drop-down and select the required sheet. You can select only one sheet per macro instance.

    Image — asset pipeline pending  
    ATV\_Excel\_Upload\_Select sheet
  - The **Select columns** field displays the list of column names available from the selected sheet. By default, it displays the column names from the first sheet.

    Image — asset pipeline pending  
    ATV\_Excel\_Upload file\_Select Columns
  - As you change the sheet selection, the **Select columns** field fetches the corresponding column names and updates accordingly.
- For further configuration, proceed to the **Select and order columns** section on this page.

If the Excel file contains errors or exceeds 10 MB, the macro displays an error message.

[Unmapped macro: refined-tab — no content to fall back on]

The Attachment option lets you to use an Excel file attached to the current Confluence page as your data source.

- Once you select **Attachment,** the macro displays the **Select page attachment** dropdown.
- The **Select page attachment** dropdown lists the Excel files attached to the current page. Select the Excel file you want to use as your data source.

  Image — asset pipeline pending  
  ATV\_Excel\_Select attachments
- Once you choose an Excel attachment, the macro automatically fetches the first sheet and first table and displays the sheet name and column names:

  - The **Select sheet** displays the list of sheets from the Excel file. By default, it displays the name of the first sheet.
  - To choose a different sheet, click the drop-down and select the required sheet. You can select only one sheet per macro instance.

    Image — asset pipeline pending  
    ATV\_Excel\_Attachment\_Select sheet
  - The **Select columns** field displays the list of column names available from the chosen sheet. By default, it displays the column names from the first sheet.

    Image — asset pipeline pending  
    ATV\_Excel\_Attachment\_Select columns
  - As you change the sheet selection, the **Select columns** field fetches the corresponding column names and updates accordingly.
- For further configuration, proceed to the **Select and order columns** section on this page.

If the Excel file contains errors or exceeds 10 MB, the macro displays an error message.

[Unmapped macro: refined-tab — no content to fall back on]

The URL option lets you use an Excel file’s direct URL as your data source.

- Once you select the **URL** option, the macro displays the **Paste file URL** field.
- In the **Paste file URL** field, paste the direct URL to your Excel file and click **Import data**.

  Image — asset pipeline pending  
  ATV\_URL\_Import Data

The macro supports only a direct link to an .xls or .xlsx file up to 10 MB.

✅ <https://abc.example.com/../Product_Inventory.xlsx>

❌ [https://abc.example.com/…/Product\_Inventory\_download](https://abc.example.com/taxables_download)

- Once you click Import data, the macro automatically fetches the first sheet and first table and displays the sheet name and column names:

  - The **Select sheet** displays the list of sheets from the Excel file. By default, it displays the name of the first sheet.
  - To choose a different sheet, click the drop-down and select the required sheet. You can select only one sheet per macro instance.

    Image — asset pipeline pending  
    ATV\_URL\_Select Sheets

The **Select columns** field displays the list of column names available from the selected sheet. By default, it displays the column names from the first sheet.

- - Image — asset pipeline pending  
    ATV\_ExcelURL\_Select Columns
- As you change the sheet selection, the **Select columns** field fetches the corresponding column names and updates accordingly.
- For further configuration, proceed to the **Select and order columns** section on this page.

If the Excel URL is invalid, or the file contains errors, or exceeds 10 MB, the macro displays an error message.

[Unmapped macro: refined-tab — no content to fall back on]

The **Select columns** field displays the column names available to display in the table.

You can remove, select, and reorder the column names as needed. The column names appear in the Confluence table in the order you select them.

- **To clear all selected columns**

  - To remove all column selections at once, click Clear All ([cross circle icon] ). After clearing, click the field and re-select column names in the required order.

    Image — asset pipeline pending  
    ATV\_Excel\_Select columns\_clearAll
- **To remove a specific column**

  - Next to the column name, click [cross circle icon] to remove it from the selection.

    Image — asset pipeline pending  
    ATV\_Excel\_SelectColumns\_clear a column
- **To select columns**

  - Click the **Select columns** field and choose the column names from the dropdown. The order you select determines the column order in the table.

    Image — asset pipeline pending  
    ATV\_Excel\_Select columns\_select

The order in which you select the column names determines the column order displayed in the Confluence table.

Once you have selected the required columns, proceed to the **Save and publish** section.

[Unmapped macro: refined-tab — no content to fall back on]

- In the *Select data source* dialog, click **Save**.

  Image — asset pipeline pending  
  ATV\_ExcelURL\_Select Columns
- The macro opens in setup mode, displaying the table with the selected column names and data.
- In setup mode, you can configure various available features, such as column filtering, row styling, search, row numbering, sorting, download, and sum-up. Refer to [Setup the Advanced Table Viewer macro features](/cms_trial/space/TBL/1765147138/Set+up+the+Advanced+Table+Viewer+macro+features/).

  Image — asset pipeline pending  
  ATV\_Excel\_source\_setup mode
- To apply the configurations, click **Save**.
- The configured table appears on the Confluence page in edit mode.

  Image — asset pipeline pending  
  ATV\_Excel\_source\_data imported\_page edit mode
- **Publish** the page to view the table in the page view mode.

  Image — asset pipeline pending  
  ATV\_Excel\_data\_page viewmode
- Your Excel data is now ready to view and analyze directly within Confluence. The full-screen view opens as an overlay on the Confluence page to provide a maximized view of data.

To know about the various terms used in the macro, refer to the [Advanced Table Viewer macro glossary](/cms_trial/space/TBL/1765245023/Advanced+Table+Viewer+macro+glossary/).