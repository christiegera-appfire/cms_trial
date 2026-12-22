# Configure Jira work items in Advanced Table Viewer macro

The Advanced Table Viewer macro supports importing Jira work items from the Jira instance linked to the current Confluence site. The macro can display up to 2,000 Jira work items. If a JQL query returns more than 2,000 work items, only the first 2,000 are shown.

**Prerequisites**

- Your organization or site administrator has established the app connection between the Advanced Tables for Confluence app and the Jira instance.
- Both Confluence Cloud and Jira Cloud must be active on the same Atlassian site.
- For more information, refer to [How to connect the Advanced Tables for Confluence app to the Jira application](/cms_trial/space/TBL/3510698190/How+to+connect+the+Advanced+Tables+for+Confluence+app+to+the+Jira+application/).

**Permission boundaries**: Jira data visibility in Confluence is strictly bound by Jira permissions, including project and work item security-level permissions, so end users see only the Jira data they already have permission to view.

**Watch the video to import Jira work items into Confluence using the Advanced Table Viewer macro**

Video transcript

Alex, an Engineering Manager, is preparing the Platform project Sprint report so stakeholders can track the planned and completed work in the current sprint.

In this video, you'll see how Alex uses the Advanced Table Viewer macro to import Jira work items.

In the Platform project Sprint report, he inserts the Advanced Table Viewer macro, clicks Connect Data Source, and selects Jira work items.

The macro loads the default Jira query and fields from the Jira site connected to this Confluence site.

To import the sprint work items, Alex enters a JQL query and clicks Search.

The macro validates the **JQL query** and returns the count of work items found. Users see only the work items they have permission to view in Jira.

The Column field shows a few default Jira fields. To show sprint status, Alex adds Sprint and Story point estimate fields and removes the Updated field, keeping the focus on sprint details.

Alex clicks **Save** to import the work items. The macro opens in setup mode, a full-screen experience for easier configuration, with the configuration options in the right panel.

Alex enables Column grouping and groups the table by Sprint and then by Priority.

To show planned effort, in the Story point estimate column properties, Alex applies the Sum group calculation.

Next, in the Status column properties, he applies a conditional COUNTIF group calculation to count only work items with Done status.

He drags the Story point estimate column to reorder the column.

Alex saves the macro configuration and publishes the page.

Alex can click Refresh at any time to update the table with the latest Jira work item details.

Stakeholders now have a clear view of planned effort and completed work for the Platform project Sprint, right inside Confluence.

If you found this video helpful, like the video and subscribe to Appfire's YouTube channel for more Advanced Tables for Confluence tutorials.

Thanks for watching!

---

This page details how to configure the Advanced Table Viewer macro to import Jira work items.

## Configure the Jira work items

[Unmapped macro: refined-tab — no content to fall back on]

- Insert the macro in a Confluence page using the macro browser or the macro shortcut (/).

  Image — asset pipeline pending  
  Advanced Tables macro shortcut for inserting Advanced Table Viewer
- On the initial setup screen, click **Connect Data Source**.

  Image — asset pipeline pending  
  connect datasource on the setup screen.
- The *Select* *data source* dialog opens.
- To configure the Jira data source, select **Jira work items** from the *Select data connector* dropdown. By default, the CSV data connector is selected.

  Image — asset pipeline pending  
  Advanced Table Viewer\_select Jira work items

- If the Jira site is not connected, the macro displays a message to connect to the Jira site.

  Image — asset pipeline pending  
  If Jira site not connected, the Advanced Table Viewer macro displays a message to connect to the Jira site

- Once you choose Jira work items, the dialog displays the following fields and details.

  Image — asset pipeline pending  
  The Advanced Table Viewer macro Jira data source dialog displays the JQL query and details

  - **Jira site**: Displays the Jira site the Advanced Tables for Confluence app is connected to. You can import Jira work items from this site.
  - **View Jira projects**: This navigates you to the Jira site projects page, displaying the projects list.
  - **JQL query**: Displays a default Jira query to import data.

    - To import the required Jira work items, enter a JQL query.

      - As you enter the query, the JQL query editor displays a real-time syntax autocomplete dropdown to quickly complete your query.
      - To validate the query and import Jira work items, click **Search** (▢ ).

        Image — asset pipeline pending  
        Validate JQL query in Jira work items dialog
    - The macro validates the **JQL query**. If valid, it returns the count of work items found; if invalid, it displays an error message.

      Image — asset pipeline pending  
      The JQL query is validated and macro returns the count of work items

- To expand the JQL query editor, click Expand editor (▢ ).
- If you need help with JQL syntax, click [Syntax help](https://support.atlassian.com/jira-service-management-cloud/docs/use-advanced-search-with-jira-query-language-jql/) (▢ ).

- **Columns**: In the Columns field, you can specify the list of Jira fields to be imported. By default, a few Jira fields such as Issue key, Summary, Status, Assignee, Priority, and Updated are preselected. You can remove fields, select more fields, and reorder them. For further configuration, proceed to the **Select and order columns** section on this page.

[Unmapped macro: refined-tab — no content to fall back on]

The **Columns** field displays a few default Jira fields as column names to import. You can remove, select, and reorder the column names as needed.

- Clear all selected columns

  - To remove all column selections at once, click **clear all** ([cross circle icon] ). After clearing, click the field and re-select column names in the required order.

    Image — asset pipeline pending  
    Remove all column names
- Remove a specific column

  - Next to the column name, click **clear** ([cross circle icon]) to remove it from the selection.

    Image — asset pipeline pending  
    remove specific column names
- Select columns

  - Click the **Columns** field and choose the column names from the list.

    Image — asset pipeline pending  
    Click columns field and choose the required Jira fields

The order in which you select the column names determines the column order displayed in the Confluence table.

Once you have selected the required columns, proceed to the **Save and publish** section on this page.

[Unmapped macro: refined-tab — no content to fall back on]

- In the *Select data source* dialog, click **Save**.

  Image — asset pipeline pending  
  Select data source\_click Save
- The macro opens in setup mode, displaying the table with the selected column names and Jira data.
- In setup mode, you can configure various available features, such as column filtering, grouping, row styling, search, row numbering, sorting, download, and sum-up. Refer to [Set up the Advanced Table Viewer macro features](/cms_trial/space/TBL/1765147138/Set+up+the+Advanced+Table+Viewer+macro+features/).

  Image — asset pipeline pending  
  Setup mode displays the Jira work items
- To apply the configurations, click **Save**.
- The configured table appears in the Confluence page edit mode.

  Image — asset pipeline pending  
  Advanced Table Viewer macro displaying Jira work items in page edit mode
- **Publish** the page to view the table in the Confluence page view mode.

  Image — asset pipeline pending  
  Advanced Table Viewer macro displaying Jira work items in page view mode
- Your Jira work items are now ready to view and analyze directly within Confluence.

- To refresh the imported Jira work items for any changes from the Jira instance, click **Refresh** (▢ ).
- You can refresh the Jira work items in setup mode, page edit mode, and page view mode.