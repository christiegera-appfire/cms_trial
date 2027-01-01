# Group tasks

## About grouping tasks

The **Group tasks**option allows you to sort and organize data using different field values with just a few clicks. To simplify data analysis, the created groups will be marked in colors, both on the task list and on the timeline, indicating the earliest start and the latest date of the tasks in a particular group.

Grouping doesn't permanently alter the WBS (task structure) - data is temporarily reorganized. As a result, the task hierarchy is not displayed when data is grouped.

See the interactive demo on how to group data in the Scope module.

<https://app.arcade.software/share/G3y942beK4POljq5Efu2>

### Security and access

Box admins, box editors, and box viewers can group tasks.

## Preconditions

Grouping is based on visible columns - if the new column view doesn't contain columns that were used for grouping, grouping is cleared.

## Activate grouping

To activate grouping:

1. Expand the **View**drop-down menu.
2. Select the **Group tasks**option.
3. Activate grouping elements to create groups.
4. Define the order of grouping elements.
5. Specify the color of grouping elements.

![Screenshot of grouping tasks in the Scope module.](/cms_trial/assets/7a31670d-60b4-490b-8396-2afc951cdbbe.png)

### Confirmation banner

When you activate a grouping, a confirmation banner appears at the top of the page; it tells you what groups are currently active.

Click X to close the banner - this will not deactivate the grouping.

![image-20261119-174843.png](/cms_trial/assets/df388489-c76a-4aa0-b263-25a6d3a6ae62.png)

### Color of a group

When grouping tasks in the Gantt module, the color is reflected:

- on the task structure
- on the timeline

![coloring-grouping.png](/cms_trial/assets/81d3c222-4789-4e1f-8175-3a5a54ca72e1.png)

## Deactivate grouping

You can click the **X** on the grouping bar to remove it the bar - this does **NOT** deactivate grouping. To deactivate grouping:

**Method 1**

1. Hover the mouse cursor over a group heading.
2. To deactivate one grouping element, click **X**.
3. To deactivate all grouping elements, click **Disable grouping**.

![Screenshot of deactivating grouping in the Gantt module.](/cms_trial/assets/d5a94dd6-0fe8-47e1-a8f1-a0e90a7ea4c7.png)

**Method 2**

1. Go to **View** > **Group tasks**.
2. Deactivate grouping by:

   1. Adjusting toggle switches.
   2. Using the **Deactivate all**button.
3. Click **Apply**.

![Screenshot of deactivating grouping in the Gantt module.](/cms_trial/assets/eb939a5d-b78e-4a02-a5dc-1f5108bb3faf.png)

## Available grouping options

To group using a specific field, make sure it is added as a column first.

#### Multi-level grouping

With the multi-level grouping method, tasks will be counted in each group. The group structure will be based on the active grouping elements. The order of grouping elements (fields) defines the group hierarchy.

A task **cannot** be duplicated, which means that a task can belong to a single group only.

### Grouping by status

If the grouping by Status is turned on, the groups are displayed in the following order:

- Open OKRs
- Closed OKRs
- TO DO work items
- IN PROGRESS work items
- DONE work items.

## Filter grouped tasks

The grouping functionality can be combined with other filters (such as search and quick filters).

![Screenshot of filtering grouped tasks in the Gantt module.](/cms_trial/assets/0615b2fd-a2ae-4761-ab6f-200eb931a6d5.png)

## Inline edit fields

When the grouping option is enabled, you can inline edit fields. To see changes, refresh the page.

See more on the [Inline edit](/cms_trial/space/SPM/1918637324/Inline+edit/) page.

## Limitations

- The **Key** and **Summary** columns cannot be used for grouping.
- All WBS (task structure operations) are disabled - when task grouping is active, the WBS structure is ignored and can't be modified.
- **Grouping task limit = 50000 tasks**. If you have more than 50000 tasks in a box, use filters (search, quick filters, date filters etc.) to narrow the scope of the operation. Then, perform grouping.

To set a task limit on how many tasks a box can have to allow grouping, go to **App settings > App Configuration > Advanced > Technical Info**.

![contentId-1918830289](/cms_trial/assets/1de8e47c-9157-4b84-95bc-f892b86a5b2e.png)

## Sort grouped tasks

The following applies to a situation when task grouping is active.

When tasks are grouped, a **sorting action is triggered**:

- By clicking the column header (the first click sorts the task in ascending order, the next one descending).
- Grouping conditions are changed.
- The page is refreshed.

Sorting does not reflect field value changes (when tasks are already sorted, changing a value won't trigger an automatic recalculation).

## 