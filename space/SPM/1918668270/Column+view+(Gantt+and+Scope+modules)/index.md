# Column view (Gantt and Scope modules)

## About the column view

Column views allow you to add different fields and configure their display and aggregation settings, which determine how data is presented.

Each box type has a predefined list of column views, which you can edit or create new ones.

The column view works the same for both the Gantt and Scope modules.

## Configuration

- To configure column views go to **Box configuration** > **Gantt type module (Gantt is the default module name used)** > **Column Views**.
- To configure the  default views and the inheritance mode, go to **App's administration** > **Box types** > **select a Box type** > **Gantt** > **Gantt is the default module name used)** > **Column Views**.
- Only a user with a minimum Box admin security role can access and manage the box configuration.
- Only a user with a minimum App admin security role can access and manage the Administration.

The column view configuration page will not be visible if the Gantt module is not active or the Inheritance mode is set to 'inherited only'.

## Active column view

Expand the drop-down menu to see the list of available column views. When you select one of them, it becomes active and is applied whenever a user opens the module or returns to it.

![Screenshot of the column views in the Gantt module.](/cms_trial/assets/0e145e32-0f86-4588-984a-8447c8b5609c.png)

## [Inheritance mode](/cms_trial/space/SPM/1918700886/Inheritance+mode/)

The column views can be inherited by the sub-level boxes when the Inheritance mode is set to "Inherited only" or "Own with inherited" in the box type configuration of the upper-level box. This way, every time you create new views or edit the existing ones, all available views will also be updated in the sub-level boxes.

## [Default column views](/cms_trial/space/SPM/1918503715/Manage+column+views/)

When the Inheritance mode is set to "Own" or "Own with inherited", App Admins can create the default column views, which will be used every time a new box of a given type is created.

## Change views

The Column View drop-down lists the available views. To switch between the views, click on one of the names. The currently used view will be displayed on the **Column View** button.

![Screenshot of the current column view in the Gantt module.](/cms_trial/assets/1be11efa-c104-4e42-a068-2f64c86663d4.png)

## Edit and create views

You can edit column views:

- In **Box configuration** > **Gantt** > **Gantt Column Views**
- Directly within the Gantt module

**Box Viewers** and **Box Editors** can dynamically modify an active column view, but don't have permission to save those changes.

**Box Admins** can additionally save changes made to the active view.

We recommend using the 'Built-in" type of fields, which display field values from all synchronized fields in Jira and connected tools. For example, the "Start date" built-in field shows the date values from all fields mapped as the start date in the Fields configuration and from connected tools, such as Trello.

To add a column, click the **plus** icon on the far right of the task list header. Use the search box to find the fields you want to add.

![Screenshot of adding a column to the view in the Gantt module.](/cms_trial/assets/24f21181-4aff-4f3c-b94e-d4eaa20aaf9c.png)

Once the view is modified, the Box admin can:

- Save changes to the active view
- Save it as a new one
- Restore the changes

![Screenshot of the available options after modifying the view in the Gantt module (save, save as, restore).](/cms_trial/assets/c06332cf-f997-4084-bdce-5e3ecf4ec469.png)

## Column configuration

Click the **Customize column** icon to:

- Pin column
- Sort tasks
- Customize
- Column info
- Resize all columns to fit
- Remove column

![Screenshot of the Customize column options available for the Start field in the Gantt module.](/cms_trial/assets/bc5c1b78-00cc-40ab-95a6-da036d50d5e9.png)

### Pin column

To pin a selected column:

1. Click the **Customize column** icon.
2. Click **Pin column** and select one of the available options:

   1. No pin
   2. Pin left
   3. Pin right

![Screenshot of the Pin column option in the Gantt module.](/cms_trial/assets/82f8a4b4-9424-4300-b183-7aba262acbdb.png)

### Sort tasks

When you sort tasks, the view is temporarily modified, and the applied changes are visible only to you.

To sort tasks:

1. Click on the **Customize column** icon.
2. Click **Sort tasks** and select one of the available options:

   1. A-Z
   2. Z-A
   3. None

![Screenshot of the Sort task option available in the Gantt module.](/cms_trial/assets/0cb61270-f8b4-43fd-a33c-50c385c8d84f.png)

### Customize column

Data from various fields can be aggregated at the parent task level, or you can change the way it is presented. For example, the status field has different aggregation options, and one of the most useful is the **Children status categories** which shows the task distribution in status categories:

![Screenshot of the Customize column options available in the Gantt module.](/cms_trial/assets/df0c2b94-a270-457d-a807-d552f44e4338.png)

### Column info

Click **Column info** to check the source of a selected column.

BigPicture built-in field:

![Screenshot of the Column info option available in the Gantt module.](/cms_trial/assets/dda9e7e7-c4fd-4096-a227-df1f8752c338.png)

Jira field:

![Screenshot of the Column info option available in the Gantt module.](/cms_trial/assets/29cdbb91-c8cb-4eb5-ba7e-173c894f66da.png)

### Resize all columns to fit

Use the **Resize all columns to fit** option to automatically adjust the width of all columns added to the current column view to the width of the task list.

![Screenshot of the Resize all columns to fit option available in the Gantt module.](/cms_trial/assets/af964d3d-4dc1-4473-8b96-893a85d9da90.png)

If there are too many columns to fit the task list width, a horizontal scroll is enabled.

![Screenshot of the Gantt module after clicking Resize all columns to fit option.](/cms_trial/assets/64b62a08-c619-42b7-96f7-1d650b3c1845.png)

### Remove column

To remove the selected column from the column view:

**Method 1:**

1. Click on the **Customize column** icon.
2. Click **Remove column**.

**Method 2:**

1. Click the **plus** icon.
2. Click the bin icon next to a column you want to remove.

![Screenshot of removing a column from the view in the Gantt module.](/cms_trial/assets/6dfc652f-019c-4ccc-bf67-82999bb6307e.png)

## Favourite views

You can mark your favorite views using the star, and your views will be displayed in a separate section of the drop-down.

![Screenshot of adding column views to favorite in the Gantt module.](/cms_trial/assets/2781b1dc-d6cd-4456-9f82-be24f3a90b6b.png)

## Delete column views

You must access **box configuration** > **Gantt/Scope** > **Column Views** to delete column views.

You can't delete the column view that is in use. At least one view has to exist at all times.

![Screenshot of deleting the column view in the box configuration.](/cms_trial/assets/79e5927c-c81e-4e69-a1b3-d669faa38173.png)

## [Field mapping](/cms_trial/space/SPM/1918635376/Fields/)

For boxes based on a single Jira project, you can configure the field mapping rules directly from a box context.

## Affects

Switching between column views may clear the [grouping](/cms_trial/space/SPM/1918830289/Group+tasks/). Grouping is based on visible columns - if the new column view doesn't contain columns used for grouping, grouping is cleared. If possible, grouping is maintained.