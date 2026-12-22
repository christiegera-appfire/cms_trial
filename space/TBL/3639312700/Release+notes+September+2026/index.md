# Release notes September 2026

**Release date**: September 17, 2026

This page outlines the updates included in the latest release of Advanced Tables for Confluence.

Version: 8.1.0

---

## New features

The **Advanced Table Viewer** and **Native Table Enhancer** macros now let you manage columns to control **column visibility** and **add calculated columns**.

For the Sum-up type Sum and Count, under Edit column calculation, you can add a condition so only matching rows are included in the summary.

## Advanced Table Viewer macro

### Manage columns

#### Manage column visibility

1. To configure column visibility in macro setup mode, enable **Manage columns**.
2. Under **Columns**, you can select or clear the checkbox and click **Save**. For more information, refer to [Manage column visibility with Advanced Table Viewer macro](/cms_trial/space/TBL/3637706822/Manage+column+visibility+with+Advanced+Table+Viewer+macro/).

   Image — asset pipeline pending  
   ATV\_deselect columns copy.png

#### Manage calculated columns

The macro now lets you create new calculated columns using values from other columns.

- To add and configure a new calculated column, either click **Add calculated column** under **Calculated columns**, or click **+** at the end of the column headers in the left panel.

  Image — asset pipeline pending  
  image-20260916-134118.png

- The *Add calculated column* dialog lets you calculate and derive a new column using the **Builder** or **Formula** tab. For more information, refer to [Manage calculated columns with Advanced Table Viewer macro](/cms_trial/space/TBL/3643965558/Manage+calculated+columns+with+Advanced+Table+Viewer+macro/).

  - **Builder**: The **Builder** tab provides a user-friendly interface to configure simple mathematical operations without writing custom syntax.

    Image — asset pipeline pending  
    ATV\_calculated column\_total cost.png

- - **Formula**: The **Formula** tab lets you write custom formulas using a formula editor.

    Image — asset pipeline pending  
    ATV\_calculated column\_Formula.png
  - After you add calculated columns, you can manage them under **Calculated columns** in the right panel.

    Image — asset pipeline pending  
    image-20260916-135247.png

## Conditional column calculation

- For the Sum-up types **Sum** and **Count**, under **Edit column calculation**, you can now add a condition to include only rows matching that condition. For more information, refer to [Column calculation with Advanced Table Viewer macro](/cms_trial/space/TBL/1540654683/Column+calculation+with+Advanced+Table+Viewer+macro/).

  Image — asset pipeline pending  
  image-20260916-135810.png

## Native Table Enhancer macro

### Manage columns

#### Manage column visibility

1. To configure column visibility in macro setup mode, enable **Manage columns**.
2. Under **Columns**, you can select or clear the checkbox and click **Save**. For more information, refer to [Manage column visibility with Native Table Enhancer macro](/cms_trial/space/TBL/3639115855/Manage+column+visibility+with+Native+Table+Enhancer+%5BBeta%5D+macro/).

   Image — asset pipeline pending  
   Native Table\_column visibility\_deselect columns copy.png

#### Manage calculated columns

The macro now lets you create new calculated columns using values from other columns.

- To add and configure a new calculated column, either click **Add calculated column** under **Calculated columns**, or click **+** at the end of the column headers in the left panel.

  Image — asset pipeline pending  
  NTE\_Add calculated column.png
- The *Add calculated column* dialog lets you calculate and derive a new column using the **Builder** or **Formula** tab. For more information, refer to [Manage calculated columns with Native Table Enhancer macro](/cms_trial/space/TBL/3676897293/Manage+calculated+columns+with+Native+Table+Enhancer+%5BBeta%5D+macro/).
- **Builder**: The **Builder** tab provides a user-friendly interface to configure simple mathematical operations without writing custom syntax.

  Image — asset pipeline pending  
  NTE\_Builder tab.png
- **Formula**: The **Formula** tab lets you write custom formulas using a formula editor.

  Image — asset pipeline pending  
  NTE\_calculated column\_Formula.png
- After you add calculated columns, you can manage them in the right panel.

  Image — asset pipeline pending  
  NTE\_manage calculated columns.png

### Conditional column calculation

- For the Sum-up types **Sum** and **Count**, under **Edit column calculation**, you can now add a condition to include only rows matching that condition. For more information, refer to [Column calculation with Advanced Table Viewer macro](/cms_trial/space/TBL/1540654683/Column+calculation+with+Advanced+Table+Viewer+macro/).

  Image — asset pipeline pending  
  NTE\_conditional sum.png

---

## Bug fixes

The following bugs are fixed in this release:

**JSON Table macro**

- Resolved the issue wherein the JSON Table macro failed to load data from JSON URLs with internal redirects. Now, the macro processes internal redirects correctly so data loads as expected.
- Resolved the issue wherein the JSON Table macro failed to load data from JSON URLs with responses exceeding 5 MB. The macro now loads the data as expected.

---

**Questions and feedback**

- Explore exciting features, pricing updates, reviews, and more on the [Marketplace](https://marketplace.atlassian.com/apps/197/advanced-tables-for-confluence?hosting=cloud&tab=overview).
- Stuck with something? Raise a ticket through our [support portal](https://appf.re/support).
- Do you love using our app? Let us know what you think [here](https://marketplace.atlassian.com/apps/197/advanced-tables-for-confluence?hosting=cloud&tab=reviews).

**Credits**

Thank you to our valued customers! Your incredible support and feedback inspire us to improve continuously. We appreciate your trust in Advanced Tables for Confluence!