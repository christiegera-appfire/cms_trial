# Import from file

You can easily import your task templates from tools like MS Project, MS Excel, CSV, or OpenDocument files. The option is available in the Gantt and Scope modules.

Box admins and Jira admins can import tasks from a file. When the [Permissions for everyone](/cms_trial/space/SPM/1918535770/App-level+permissions/) option is enabled, every logged-in user can import tasks from a file.

To import tasks from a file:

1. Expand the **Tasks** menu.
2. Select **Import from file**.

![Screenshot of the Import from file option in the Gantt module.](/cms_trial/assets/b55a7e60-d50f-4c51-befa-940bbd9f2e8e.png)

## Upload a file

The maximum file upload size is 300MB. The following file types are supported:

- .mpp
- .mpx
- .xls
- .xlsx
- .ods
- .csv

## Import data from MS Project

Once you import a file from MS Project, all columns with data will be automatically detected.

Check a list of supported fields in the *Supported fields* section below.

To import tasks:

1. Expand the **Tasks** menu.
2. Select **Import from file**.
3. Upload a file.
4. Select how the tasks should be converted:

   1. Jira work items (parents will be converted to default work item types)
   2. Jira work items (parents will be converted to epics)
   3. BigPicture tasks
5. Select the Jira space where the work items will be created. For more info, see the *Select Jira space* section below.
6. Add Jira labels to identify imported tasks.
7. Enable **Add labels as an additional filter for the box scope** if you want the entered labels to be added as filters on the [Work items from Jira](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=spm&title=Populate%20a%20box%20with%20work%20items%20from%20Jira&linkCreation=true&fromPageId=1918800781) page.
8. Decide whether the [ASAP mode](/cms_trial/space/SPM/1918865340/Strong+dependencies+(App+configuration)/) for dependencies should be on or off.
9. When ready, click **Import**.

![Screenshot of importing a Microsoft Project file with tasks in the Gantt module.](/cms_trial/assets/597442f6-bb2c-4b28-9199-e72a56d45cb5.png)

Note that sub-tasks will be imported as default work item types.

To see a real example, watch the video below.

## Import data from MS Excel / OpenOffice

When importing MS Excel or OpenOffice files, you need to define the columns corresponding to the imported data. To simplify this step, BigPicture tries to recognize the column names and completes the fields accordingly.

Check a list of supported fields in the *Supported fields* section below.

To import tasks:

1. Expand the **Tasks** menu.
2. Select **Import from file**.
3. Upload a file.
4. Select how the tasks should be converted:

   1. Jira work items (parents will be converted to default work item types)
   2. Jira work items (parents will be converted to epics)
   3. BigPicture tasks
5. Select the Jira space where the work items will be created. For more info, see the *Select Jira space* section below.
6. Add Jira labels to identify imported tasks.
7. Enable **Add labels as an additional filter for the box scope** if you want the entered labels to be added as filters on the [Work items from Jira](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=spm&title=Populate%20a%20box%20with%20work%20items%20from%20Jira&linkCreation=true&fromPageId=1918800781) page.
8. Match the columns from the selected file to the corresponding task fields. You can set the relationships between tasks (**Parent row** and **Link** columns).
9. When ready, click **Import**.

![Screenshot of importing an Excel file with tasks in the Gantt module.](/cms_trial/assets/1c2cdd33-65d3-4baa-bdb9-66f697cd4c0b.png)

## Import tasks without dates

The import mechanism supports both single-date and undated tasks in the file. These tasks will be imported with one date or without dates.

## Supported fields

The table below presents the supported fields for particular files.

| **Supported field** | **Files - .xls, .xlsx, .csv, .ods (column name)** | **Files - .mpp, .mpx (column name)** |
| --- | --- | --- |
| Summary | ("Summary") | ("Task Name") |
| Start Date | ("Start Date") | ("Start") |
| End Date | ("End Date") | ("Finish") |
| Work item type | ("Work item Type") | - |
| Assignee | ("Assignee") | ("Resource Name") |
| Original Estimate | ("Original Estimate") | ("Work") |
| Milestone | - | ("Milestone") |
| Baseline Start Date | - | ("Baseline Start") |
| Baseline End Date | - | ("Baseline Finish") |
| Progress | - | ("% Complete") |

## Select Jira space

To carry out the import successfully, you need to define a Jira space where the imported work items should be created. Tasks are visualized in BigPicture and must exist somewhere in Jira itself.

You can:

- Use one of your current spaces. New items will be added to the existing ones.
- You can also set up a new, empty Jira space in advance. It is possible to create a new Jira space using the **Create with shared configuration** option. This will result in copying the Jira space setup (permission, notification, work item security, workflow, work item types, work item type screen, and field configuration). For more information, refer to the screenshots below.

Expand to see the steps

1. Go to **Jira** > **Spaces**.
2. Click **Create Space**.
3. Click **Create with shared configuration**.

   ![Screenshot of creating a project with shared configuration.](/cms_trial/assets/af352d11-2c48-4b6d-8116-2e908bbe2824.png)
4. Choose a space.

   ![Screenshot of creating a project with shared configuration.](/cms_trial/assets/b899ee26-a614-45cd-b1d7-020791e53345.png)
5. Provide the name and key.
6. Click **Submit**.

   ![Screenshot of creating a project with shared configuration.](/cms_trial/assets/1576d1b3-4fe9-48d2-9331-b6924db4a047.png)

## XLSX data format

If the .xlsx file has been created by exporting BigPicture data, it can be easily imported.

Otherwise, ensure that data is formatted in the following way:

![Screenshot of an XLSX file.](/cms_trial/assets/2e1e1170-f883-420c-b630-6e2d255a5ffa.png)

**Start date, End date** - can be read in the following formats:

- yyyy-MM-dd (e.g. 2021-12-31)
- dd-MM-yyyy (e.g. 31-12-2021)
- MMM/dd/yyyy (e.g. Dec/31/2021).

**Parent Row** - the Excel row in which the parent of the task is

![Screenshot of a parent row in an imported file.](/cms_trial/assets/fd0406b6-1e33-46aa-bfed-a384a5db415a.png)![Screenshot of the parent task on the task tree.](/cms_trial/assets/07d1f7bc-c63d-4d0e-b17f-7aa84635e7be.png)

**Link** - a cell with dependencies/links, for example, 16FS-1 or 21SS+1, where:  
16, 21 - pointer to Excel's row with the linked task;  
FS, SS - link type:

- FS - finish to start;
- SS - start to start;
- FF - finish to finish;
- SF - start to finish.
- -1/+1 - link lag in days.

![Screenshot with an example of a link cell.](/cms_trial/assets/352abadc-f909-4194-ae86-d7553087010c.png)

In this case:

- The target of a link is in row 33
- Start to finish link
- 0 lag days

![Screenshot with an example of an imported file.](/cms_trial/assets/b6cfc44f-67a7-4366-b450-acfdeffc0841.png)![Screenshot with an example of the task tree before exporting.](/cms_trial/assets/60b36116-3708-402d-ad7e-17df432129c9.png)

## Possible problems and solutions

### The Import from file option is greyed out.

The scope type dictates whether the option is available. If a box was created using a box type with **own scope**, the option is available.

For boxes with **sub** and **none** scopes, the **Import from file** optionis **unavailable.**

### Required fields

Make sure that all fields have been set to **optional** in the Jira field configuration before importing a file.

The process of making this adjustment is demonstrated below.

Expand to see the steps

To copy the existing configuration:

1. Go to **Jira** > **Work items** > **View Field Configuration Schemes**.
2. Click **Copy**.

   ![Screenshot of copying a field configuration scheme in Jira.](/cms_trial/assets/47d8b450-cb93-4085-b9bb-0bfe36bf79f4.png)
3. Provide a name and description.

   ![Screenshot of providing a name and description for a field configuration scheme in Jira.](/cms_trial/assets/c4f6824c-dae9-4abd-b8f7-daf9d7456866.png)
4. Click on the field configuration name and change all items to **optional** within it.

   ![Screenshot of changing fields to optional in Jira.](/cms_trial/assets/3ed8a3d7-d35e-4913-a543-1da9b70a2978.png)
5. Return to **Jira** > **Work items** > **View Field Configuration Schemes**.
6. Click the **Add field configuration scheme**.

   ![Screenshot of adding a new field configuration scheme in Jira.](/cms_trial/assets/47f03b9b-d376-483e-8e32-ebc372baca3e.png)
7. Provide a name and description.
8. Make sure that the correct **Field Configuration** is associated with the scheme. To make changes, click the **Edit** button.

   ![Screenshot of the Field Configuration column.](/cms_trial/assets/254c9c6b-905f-4790-ac40-a8325d795590.png)
9. Go to the Jira space that is added to the box scope (the space Jira issues will be copied to).
10. Under the **Fields** tab, click **System Default Field Configuration**.

    ![Screenshot of the System Default Field Configuration section in a Jira project.](/cms_trial/assets/2d7fa1b7-8bec-48d9-9b90-2e8ad158e53b.png)
11. Expand the **Actions** drop-down menu and select **Use a different scheme**.

    ![Screenshot of the Actions menu under the Fields tab in a Jira project.](/cms_trial/assets/d71db1e4-40ed-49e7-9268-638fb853c8b3.png)
12. Select the Scheme from the drop-down menu and click Associate to confirm.

    ![Screenshot of changing the field layout configuration association in a Jira project.](/cms_trial/assets/b69f4df0-638f-4341-9a54-7e7b8a982893.png)

### Mapping task assignee

By importing from .mpp files, the system maps information about task assignees, so imported values are correct. To make sure the **Assignee** value is imported correctly, double-check if the value in the **Resource name** field in the .mpp file is the same as the value in the user's **full name** field in Jira (the case of characters will be ignored).

If there is no user match, the **Assignee** field will be set to **Unassigned**.

### Circular link dependencies

Once the file is imported, the application will not create strong dependencies if the circular dependency is identified (circular dependencies also include parent dependencies).

### Link ID

- Link with missing ID
- Missing Parent Task ID

### Period check failure

The start date is later than the end date.