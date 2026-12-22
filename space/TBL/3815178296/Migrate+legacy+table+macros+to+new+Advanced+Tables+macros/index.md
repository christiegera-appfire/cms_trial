# Migrate legacy table macros to new Advanced Tables macros

## Overview

The Advanced Tables for Confluence app is deprecating the CSV, JSON Table, and Table Plus legacy macros. You can migrate these macros to Advanced Table Viewer and Native Table Enhancer, which receive ongoing updates and new features.

This page guides Administrators on how to migrate legacy macros - CSV, JSON Table, and Table Plus macros to the new macros. Administrators can scan a space for legacy macros, review the expected changes, and migrate the selected macros in bulk.

### **Legacy macro mapping**

The following table shows which macro replaces each legacy macro.

| **Legacy macro** | **New macro** |
| --- | --- |
| CSV | Advanced Table Viewer |
| JSON Table | Advanced Table Viewer |
| Table Plus | Native Table Enhancer |

### Limitations

- Migration does not support the Attachment Table macro.
- Migration skips Table Plus macros that contain no content, Jira content, or only text.
- Migration skips JSON Table macros that contain nested table structures or load data from an attachment, profile, or URL.
- Migration skips CSV macros that contain no content.
- If a CSV macro uses a data profile, the profile must remain available after migration. Otherwise, the migrated macro displays an error message.
- Migration does not include blog posts and draft pages.
- Migration fails for macros that use files larger than 10 MB because the Advanced Table Viewer macro supports file sizes of up to 10 MB.
- You can migrate macros in one Confluence space at a time.
- You can't roll back an entire bulk migration. However, you can restore an earlier version of an individual page from its Confluence version history to reverse its migration changes.

## Migrate legacy macros

You need Confluence administrator permissions to migrate legacy macros.

### Navigate to the Migration page

1. Log in as a Confluence administrator and click **Settings**(▢).
2. In the left navigation, under **Apps**, click **Advanced Tables Configuration**.
3. The **Advanced Tables** **Configuration** page opens.

   Image — asset pipeline pending  
   AT\_configuration page.png
4. To open the Migration page, click **Migration**.
5. To start the migration process, click **Set up migration**.

   Image — asset pipeline pending  
   Legacy macro\_migration page.png

### Set up migration

The Set up migration page shows the steps to migrate legacy macros.

The migration process has three steps:

1. [Select space](#Select-space)
2. [Select macros](#Select-macros)
3. [Review and Run migration](#Review-and-Run-migration)

Image — asset pipeline pending  
Legacy macros\_Set up migration.png

#### Select space

Select the Confluence space containing the legacy macros you want to migrate. You can migrate a single space at a time.

1. In this step, define the scope of migration:

- **Space**: Select a space to scan pages with legacy macros.
- **Label**: This is optional, and you can enter only one label.

  - Enter a label to scan only pages with that label. The pages matching the specified label are scanned for legacy macros.
  - Leave the field empty to scan all pages in the selected space that contain legacy macros.

1. To start the scan, click **Scan space**.

Image — asset pipeline pending  
Set up migration\_select space and label.png

#### Select macros

After the scan completes, the page displays a list of legacy macros found on each page and live docs, along with their impact and expected changes during migration.

Image — asset pipeline pending  
Legacy migration\_step2\_select macros.png

- Pages already migrated completely do not appear again in a later scan.
- If no macros are found, it displays a message.

Image — asset pipeline pending  
No macros found.png

- To view pages and macros with specific impact, navigate to the **All**, **No data loss**, **With changes**, and **Blocked** tabs. Each displays a table listing pages, macros, and details about the specific impact and expected changes.

| **Tab** | **Description** |
| --- | --- |
| All | Displays all legacy macros found during the scan.  Image — asset pipeline pending Legacy migration\_step2\_select macros.png |
| No data loss | Displays macros that can be migrated without data loss.  Image — asset pipeline pending Step 2\_No data loss.png |
| With changes | Displays macros that can have visual or functional changes after migration.  Image — asset pipeline pending Step 2\_with changes.png |
| Blocked | Displays macros that can’t be migrated. These macros are automatically excluded from bulk migration.  Image — asset pipeline pending Step 2\_migration blocked.png |

- Each tab contains the following columns.

  - - **Page/Macro**: Displays the page name and the number of macros with expected changes. Expand a page to see the macros.
    - **Impact**: Impact shows the type of changes you will see after migration, such as visual differences, functionality changes, or no data loss. If a macro cannot be migrated, the impact is *Migration blocked*.
    - **Expected changes**: This column provides details on the visual changes you will see after migration and any post-migration checks needed. For macros with blocked migration, it explains why migration is not possible.
- To continue:

1. 1. Select the macros you want to migrate.
   2. Clear the selection for any macros you want to exclude.
   3. Click **Review migration**.

Image — asset pipeline pending  
Legacy migration\_review migration.png

- To navigate to the previous screen, click **Back**.
- To navigate back to the main **Migration** screen, click **Back to migration**.
- To find specific pages or macros, use the **search bar**.

#### **Review and Run migration**

The **Review and Run migration** screen shows the final migration details. It displays the number of pages and macros selected for migration, with full details in the table.

You cannot roll back a bulk migration. To reverse the migration changes on an individual page, restore an earlier version of that page from its Confluence version history.

- Review the selected pages, macros, and migration impact.
- To change your selection, click **Edit selection** or **Back**.
- Read the bulk migration acknowledgment and select the checkbox.
- Click **Run migration**.

  Image — asset pipeline pending  
  Legacy migration\_review and run migration.png

- If you delete a selected page after scanning but before running the migration, migration fails for that page.
- If any of the pages selected for migration is edited and published just before running the migration, the migration uses the latest edited version of macros on that page.

#### Migration results

After the migration completes, the results page displays the migration status and details for each macro.

The migration result can be:

| **Migration result** | **Description** |
| --- | --- |
| Migration completed successfully | All selected macros are migrated successfully. |
| Migration completed with errors | Some macros were migrated, and some failed. |
| Migration failed | None of the macros were migrated. |

- The results table includes the list of pages and macros migrated:

  - **Result**: Shows the migration result for each macro.
  - **Changes or error column**: Describes any visual or functional changes, recommended post-migration checks, or errors encountered during migration.
- To view the list of pages and macros with specific impact, navigate to the **All**, **No data loss,** **With changes, and Failed** tabs. Each displays a table listing migrated macros and impact details.
- Click **Done** to return to the Migration page.

  Image — asset pipeline pending  
  Legacy migration\_migration results.png

#### View pages after migration

To open a migrated page from the migration results, click the page name.

Image — asset pipeline pending  
Legacy\_view page after migration.png

If a legacy macro is not configured correctly or its format is not supported, the page shows the error: *The macro is not configured correctly*.

## Migration history

Advanced Tables records each migration, including migrations that are completed, failed, and completed with errors. You can review previous migrations in the Migration history section.

The **Migration history** section displays the details for each migration, such as Date, Space, Scope, Status, Created by, and Actions.

Image — asset pipeline pending  
AT\_Migration history.png

- **Date:** The date when the migration ran.
- **Space:** The Confluence space included in the migration.
- **Scope:** The migration scope.
- **Status:** The migration status - Completed, Failed, or Completed with errors.
- **Created by:** Who initiated the migration.
- **Actions:** This column displays the actions based on the migration result status.

  - **View**: A migration record with **Completed** and **Completed with errors** status shows the **View** action.

    - Click **View** to review the complete details of the Migration result.

      - For migrations with **Completed with errors** status, you have an option to retry the migration for the failed macros.
      - To re-run the migration only for the failed macros, click ▢ > **Retry failed macros**.

        Image — asset pipeline pending  
        Completed with errors\_retry.png
  - **Retry**: A migration record with **Failed** status shows the **Retry** action.

    - Click **Retry** to re-run a failed migration.
    - You can remove a failed migration from the Migration history; click ▢ > **Remove migration**.

      Image — asset pipeline pending  
      Legacy macro\_Remove migration.png
    - The *Remove migration* warning dialog opens.
    - To confirm, click **Remove migration**. This removes this record from the migration history.

      Image — asset pipeline pending  
      image-20261102-121035.png