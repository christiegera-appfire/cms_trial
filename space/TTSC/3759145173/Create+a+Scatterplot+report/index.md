# Create a Scatterplot report

Scatterplot reports help you visualize work item cycle times and SLA performance over a selected period. You can create a **Workflow-based** report to analyze how long work items take to move between statuses, or an **SLA-based** report to compare completed SLA cycles against their targets.

This guide explains how to create and configure both report types in Time to SLA.

## Create a new report

1. In Time to SLA, go to **Reports**.
2. Select **Scatterplot** from the reports gallery, or open **Scatterplot reports** from the sidebar and click **Generate report**.

   ![A workflow-based Scatterplot configuration.  ](/cms_trial/assets/088e312a-d0fe-41ee-a923-99236c2fe635.png)
3. Enter a descriptive **Name** for your report.
4. Under **Report type**, select one of the following:

   - **Workflow-based:** Tracks time spent between selected statuses.
   - **SLA-based:** Shows target time consumed for each SLA.
5. Select the reporting period:

   - **Date field:** Choose the date used to determine which records fall within the report. The default is **Work item resolution date** for Workflow-based reports and **SLA start date** for SLA-based reports.
   - **Date range:** Choose a predefined period, such as **Past 90 days**, or select **Custom** to enter a start and end date.
6. Under **Filter by**, define which work items to include. Select a **Filter type**:

   - **Basic filter:** Select one or more spaces and use **Filter +** to add conditions.
   - **Work item filter:** Use an existing saved Jira filter.
   - **JQL:** Enter a JQL query to specify the work items.
7. For example, you can select your support space and filter for high-priority work items to analyze urgent customer requests.
8. Under **Work item fields**, select the fields you want to use in your report, such as **Priority**, **Assignee**, or **Work type**. These fields are available for coloring data points, filtering results, and organizing report tables.
9. Under **Clustering**, select a field from **Color by** to distinguish categories on the chart. For example, selecting **Priority** assigns different colors to work items based on their priority.

   The nine values with the most data points get individual colors. Any remaining values are grouped under **Others**.
10. Configure the settings for your selected report type:

    **For Workflow-based reports:**

    - Under **Calendar**, select the calendar used to calculate cycle time. The default is **24/7 Calendar (Default)**.
    - Under **Cycle time calculation**, choose the **Start status** and **Stop status**. Tracking starts when a work item first enters a selected start status and ends the last time it enters a selected stop status.

      You can select individual statuses or Jira status categories. For example, select **All In Progress statuses** and **All Done statuses** to measure how long work items take to complete after work begins.
11. **For SLA-based reports:**

    - ![An SLA-based Scatterplot configuration.  ](/cms_trial/assets/4783b4ba-8dd9-4a77-a364-077f65fc5a67.png)

      Under **SLAs**, use **Include SLAs** to select the SLAs you want to analyze. By default, all SLAs are included.

      SLA-based reports use each SLA's existing configuration and calendar, so you don't need to configure cycle time calculation separately.
12. Click **Generate** to create and save the report.

Your report opens with an interactive chart, performance metrics, and tables containing the underlying data. You can access it later from **Reports** > **Scatterplot reports**.

For help interpreting the results, see [**Analyze a Scatterplot report**](/cms_trial/space/TTSC/3759112393/Analyze+a+Scatterplot+report/).

## Edit an existing report

To change an existing report, open it from **Scatterplot reports** and click the **Configure** icon. Update the settings, then click **Generate** to update the report or **Generate as new** to save a separate version.