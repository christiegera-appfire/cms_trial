# Board module

## Board module (old navigation)

Click to expand the guide

## About the Board module

The **Board** module is a powerful tool whose primary purpose is to visualize and highlight new feature delivery dates and cross-team dependencies. However, if you work in non-agile teams, you can plan your tasks and coordinate the work you plan with the other teams.

The Board module is very helpful during planning sessions (such as Program Increment (PI) Planning or Iteration planning) as it can show capacities across different teams. But there is much more the Board module can help you with. For example, it can boost the way you monitor [timebox](/cms_trial/space/SPM/1918766987/Timeboxes/) execution thanks to its built-in reporting features and various progress bars that will help you and your team stay on track.

Image — asset pipeline pending  
Main view of the Board module

The Board module also incorporates a timeline that shows important events or milestones. Plus, you can customize the task cards by using the [card view creator](/cms_trial/space/SPM/1918832263/Card+view+creator/).

Image — asset pipeline pending  
The Board module, The Essentials option chosen

## Board hierarchy

The Board module utilizes the concept of the [box hierarchy](/cms_trial/space/SPM/1918535907/Box+hierarchy/), which needs to be configured first in the Overview module. You can zoom in on three levels of boxes, for example:

- Program
- Program Increment
- Iteration

If you create multiple sub-boxes, the board can display up to two levels.

The data on the Board can be displayed at one or two levels, such as the iteration level only or the program increment and iteration levels.

## Main features

The table below describes the Board's main features:

| **Feature** | **Description** |
| --- | --- |
| [+Add task](/cms_trial/space/SPM/1918800322/Create+tasks/) | Use this option to add tasks by:   - Creating new tasks in the host platform (the host platform is the Jira instance you are currently using) - Creating basic tasks   Use this option to access the scope definition page:   - Manage [scope definition](/cms_trial/space/SPM/1918634319/Populate+a+box+with+work+items+from+Jira/)   Image — asset pipeline pending add-task.png |
| Swimlane picker | Display or hide swimlanes of various types.  Image — asset pipeline pending swimlane-picker.png |
| Timebox reports | Generate instant reports using charts for each timebox.  Image — asset pipeline pending tiembox-reports.png |
| View | Adjust the way cards are displayed or quickly collapse all the team swim lanes to get an overview of your teams' progress. View settings include the following features:   - **Layout**    - Compact   - Regular   - Wide - **Totals**    - Type      - None     - Work progress     - Capacity allocation   - Aggregate by      - Story points     - Original Estimates     - Remaining Estimates - [Task warnings](/cms_trial/space/SPM/1918636230/Task+warnings+(Board+module)/) - [Show objectives](/cms_trial/space/SPM/1918408027/Add+associated+work+to+goals/)   Image — asset pipeline pending Board module view options. |
| Dependencies | Expand or collapse the dependencies for better visibility.  Image — asset pipeline pending Option for expanding and collapsing dependencies in the board module. |
| Dependencies / Browse dependencies | Display different dependency types and resolve conflicts. Click **Browse dependencies** to open dependencies in the Infobar panel.   - Incorrect dependencies (red) - target tasks are planned in previous timeboxes. - Dependencies at risk (orange) - target tasks are planned in the same timeboxes. - Correct dependencies (green) - target tasks are planned in next timeboxes. - Dependencies out of view (purple) - target tasks are out of view.   Image — asset pipeline pending board-module-link.png |
| Export | To unlock the export features, install the BigTemplate App from the [Atlassian Marketplace.](https://marketplace.atlassian.com/apps/1215229/bigtemplate-export-to-pdf-word-excel?hosting=cloud&tab=overview) PDF image export requires NodeJS installation.  You can Export the Board module data using the "**Export**" button:  Image — asset pipeline pending board-module-export-1.png  Image — asset pipeline pending board-module-export.png |
| Inline editable field | You can inline edit the text and number fields both on a task card and within the backlog.  Inline edit the **Summary** field:  Image — asset pipeline pending board-module-inline.png  Image — asset pipeline pending contentId-1918796888  Inline edit the **"Status"** field:  Image — asset pipeline pending inline-status.png |
| Card views | Change the layout of the task card and add different fields to provide the right level of information for your team.  Image — asset pipeline pending system-deafult.png |
| Capacity planning | Define the capacity of teams and team members.  Image — asset pipeline pending capacity-planning.png |
| Quick filters | Filter data using previously created JQL filters in program configuration.  Image — asset pipeline pending quick-filters.png |
| Show full scope | Load tasks from lower-level Boxes/hide tasks in lower level Boxes:   - When the filter button is pressed (dark grey background, white icon), only tasks planned on the level you currently see are visible. Tasks planned for lower-level Boxes are hidden. - All tasks are shown when the filter button is not pressed (light grey background, dark icon).   The button doesn't affect the backlog on the right because the backlog has its own separate show/hide lower-level tasks button.  Image — asset pipeline pending currently-all-tasks-2.png |
| Show tasks with dependencies | Hide tasks that don't have any dependencies:   - When the filter button (dark grey background, white icon) is pressed, only tasks with dependencies are visible. Tasks without dependencies are hidden. - All tasks are shown when the filter button is not pressed (light grey background, dark icon).   The button doesn't affect the backlog on the right - only task cards on the left are affected.  Image — asset pipeline pending all-tasks-dependencies.png |
| Search box | Quick search your tasks using:   - Task summary search - JQL search   Image — asset pipeline pending search-field.png |
| Timebox info | Additional information about the selected Timebox, which includes the Timebox ID.  Image — asset pipeline pending timebox-edit.png  Image — asset pipeline pending timebox-edit-2.png |
| Full-screen mode | Use this mode to hide Jira's and shared App headers.  Image — asset pipeline pending fullscreen-mode.png |
| Timeline | Dynamic timeline with "Today" and "Zoom" buttons. Click on the timeline's arrows to navigate between Iteration and Program Increments or to add a marker or an important event.  Image — asset pipeline pending zoom-in-out.png |
| [Infobar](/cms_trial/space/SPM/1918633681/Infobar+(Board)/) | The **Infobar** in the Board module provides information on crucial box content aspects, including:   - Backlog - Dependencies - Warnings   Image — asset pipeline pending backlog.png |
| Back to backlog | Right-click on a task and select **Back to backlog** to move a task to the backlog.  Image — asset pipeline pending back-to-backlog.png |
| Create a task-based objective | You can create a task-based objective directly in the Board module. Right-click on a task (Jira issue/basic task) and select **Create objective based on this task**.  Image — asset pipeline pending create-objectives.png  A new objective is immediately visible in the [Objectives module](/cms_trial/space/SPM/1918535323/Goals+module/).  Image — asset pipeline pending objectives-modules.png |
| [Aggregate: Totals](/cms_trial/space/SPM/1918666880/Aggregations/) | Totals will help you plan and monitor the execution of your timeboxes (like PIs and Sprints). You can also use past data to analyze your teams' performance in depth. |
| [Live sync](/cms_trial/space/SPM/1918765626/Live+sync/) | Jira admins can enable the Live sync feature. When enabled, any change to the tasks and the scope of the box will be updated. |
| [Undo](/cms_trial/space/SPM/1918636457/Undo+operation+on+task/) | Undo the last action.  **Important:** Only a single action can be undone.  The Undo button is grayed out by default. It becomes available when the user performs an operation that can be undone. Performing an undo operation OR reloading the page makes the Undo button grayed out again.  Image — asset pipeline pending undo-button.png |
| [Task multiselect](/cms_trial/space/SPM/1918767649/Multiselect+(Board+module)/) | You can streamline your work by selecting and moving multiple tasks. |

## Constraints

**A task must be in the scope of a Box**  
Tasks based on external sources (Jira) have to be added to the scope of a box. The scope of a box can be changed in the scope definition section (Box configuration).

[Unmapped block: nestedExpand]

**To be visible as a card on the Board**

[Unmapped block: nestedExpand]

## Board module (new navigation)

Click to expand the guide

## About the Board module

The **Board** module is a powerful tool whose primary purpose is to visualize and highlight new feature delivery dates and cross-team dependencies. However, if you work in non-agile teams, you can plan your tasks and coordinate the work you plan with the other teams.

The Board module is very helpful during planning sessions (such as Program Increment (PI) Planning or Iteration planning) as it can show capacities across different teams. But there is much more the Board module can help you with. For example, it can boost the way you monitor [timebox](/cms_trial/space/SPM/1918766987/Timeboxes/) execution thanks to its built-in reporting features and various progress bars that will help you and your team stay on track.

Image — asset pipeline pending  
Screenshot of the Board module in BigPicture.

The Board module also includes a timeline that highlights key events and milestones. Plus, you can customize the task cards by using the [card view creator](/cms_trial/space/SPM/1918832263/Card+view+creator/).

Image — asset pipeline pending  
Screenshot of the Board module with the Current view menu expanded.

See the video to learn more about the module.

## Board hierarchy

The Board module utilizes the concept of the [box hierarchy](/cms_trial/space/SPM/1918535907/Box+hierarchy/), which needs to be configured first in the Overview module. You can zoom in on three levels of boxes, for example:

- Program
- Program Increment
- Iteration

If you create multiple sub-boxes, the board can display up to two levels.

The data on the Board can be displayed at one or two levels, such as the iteration level only or the program increment and iteration levels.

## Main features

The table below describes the Board's main features:

| **Feature** | **Description** |
| --- | --- |
| [Tasks](/cms_trial/space/SPM/1918800322/Create+tasks/) | Use this option to add tasks by:   - Creating new Jira work items in the host platform (the host platform is the Jira instance you are currently using). - Creating BigPicture tasks.   Use this option to access the [Add work items from Jira](/cms_trial/space/SPM/1918634319/Populate+a+box+with+work+items+from+Jira/) page:  Image — asset pipeline pending Screenshot of the Tasks menu in the Board module. |
| Swimlane picker | Display or hide swimlanes of various types.  Image — asset pipeline pending Screenshot of the swimlane picker in the Board module. |
| Timebox reports | Generate instant reports using charts for each timebox.  Image — asset pipeline pending Screenshot of the Reports view in the Board module. |
| View | Adjust the way cards are displayed or quickly collapse all the team swim lanes to get an overview of your teams' progress. View settings include the following features:   - **Dependencies**    - Expand dependencies   - Collapse dependencies - **Sort A-Z/Z-A by**    - Priority, Icon, Key, Summary, Status, Reporter, Assignee - **Layout**    - Compact, Regular, Wide - [**Aggregation**](/cms_trial/space/SPM/1918666880/Aggregations/)    - Type      - None, Work progress, Capacity allocation   - Aggregate by      - Story points, Original Estimates, Remaining Estimates - [**Task warnings**](/cms_trial/space/SPM/1918636230/Task+warnings+(Board+module)/) - [**Objectives**](/cms_trial/space/SPM/1918408027/Add+associated+work+to+goals/)   Image — asset pipeline pending Screenshot of the View menu in the Board module. |
| Dependencies / Expand dependencies | Display different dependency types and resolve conflicts.  Click **View** > **Dependencies** > **Expand dependencies** > **Browse dependencies** to open dependencies in the Infobar panel.   - Incorrect dependencies (red) - target tasks are planned in previous timeboxes. - Dependencies at risk (orange) - target tasks are planned in the same timeboxes. - Correct dependencies (green) - target tasks are planned in the next timeboxes. - Dependencies out of view (purple) - target tasks are out of view.   Image — asset pipeline pending Screenshot of the Browse dependencies button in the View menu in the Board module. |
| Export | To unlock the export features, install the BigTemplate App from the [Atlassian Marketplace.](https://marketplace.atlassian.com/apps/1215229/bigtemplate-export-to-pdf-word-excel?hosting=cloud&tab=overview) PDF image export requires NodeJS installation.  You can export the Board module data using the **Export** button.  Image — asset pipeline pending Screenshot of the Export button in the Board module. |
| Inline editable field | You can inline edit the text and number fields both on a task card and within the backlog.  Inline edit the **Summary** field:  Image — asset pipeline pending Screenshot of the Summary field inline edited in the Board module.  Image — asset pipeline pending Screenshot of the Summary field inline edited in the Board module.  Inline edit the **Status** field:  Image — asset pipeline pending Screenshot of the Status field inline edited in the Board module. |
| Card views | Change the layout of the task card and add different fields to provide the right level of information for your team.  Image — asset pipeline pending Screenshot of the Current view menu in the Board module. |
| Capacity planning | Define the capacity of teams and team members.  Image — asset pipeline pending Screenshot of the Capacity planning view in the Board module. |
| Filters | Filter data using previously created JQL filters in program configuration.  Image — asset pipeline pending Screenshot of the Filters button in the Board module. |
| Show full scope / Show only tasks not planned on a lower level | Load tasks from lower-level boxes/hide tasks in lower-level boxes:   - When the filter button is checked, only tasks planned on the level you currently see are visible. Tasks planned for lower-level boxes are hidden. - All tasks are shown when the filter button is unchecked.   This doesn't affect the backlog on the right - only task cards on the left are affected.  Image — asset pipeline pending Screenshot of the Filter options in the Board module. |
| Show tasks with dependencies | Hide tasks that don't have any dependencies:   - When the filter button is checked, only tasks with dependencies are visible. Tasks without dependencies are hidden. - All tasks are shown when the filter button is unchecked.   This doesn't affect the backlog on the right - only task cards on the left are affected.  Image — asset pipeline pending Screenshot of the Filter options in the Board module. |
| Search box | Quickly search your tasks using:   - Task summary search - JQL search   Image — asset pipeline pending Screenshot of the search box in the Board module. |
| Timebox info | Additional information about the selected timebox, which includes the timebox ID.  Image — asset pipeline pending Screenshot of the timebox info in the Board module. |
| Timeline | Dynamic timeline with Today and Zoom buttons.  Click the timeline's arrows to navigate between iterations and program increments or to add a marker or an important event.  Image — asset pipeline pending Screenshot of the timeline buttons. |
| [Infobar](/cms_trial/space/SPM/1918633681/Infobar+(Board)/) | The **Infobar** in the Board module provides information on crucial box content aspects, including:   - Backlog - Dependencies - Warnings - [Reports](/cms_trial/space/SPM/2481848664/Contextual+reports/)   Image — asset pipeline pending Screenshot of the Infobar panel in the Board module. |
| Back to backlog | Right-click a task and select **Back to backlog** to move it to the backlog.  Image — asset pipeline pending back-to-backlog.png |
| Create a task-based objective | You can create a task-based objective directly in the Board module. Right-click on a task (Jira work item/BigPicture task) and select **Create objective based on this task**.  Image — asset pipeline pending create-objectives.png  A new objective is immediately visible in the [Objectives module](/cms_trial/space/SPM/1918535323/Goals+module/).  Image — asset pipeline pending objectives-modules.png |
| [Live sync](/cms_trial/space/SPM/1918765626/Live+sync/) | Jira admins can enable the Live sync feature. When enabled, any change to the tasks and the scope of the box will be updated. |
| [Undo](/cms_trial/space/SPM/1918636457/Undo+operation+on+task/) | Undo the last action.  **Important:** Only a single action can be undone.  The Undo button is grayed out by default. It becomes available when the user performs an operation that can be undone. Performing an undo operation OR reloading the page makes the Undo button grayed out again. |
| [Task multiselect](/cms_trial/space/SPM/1918767649/Multiselect+(Board+module)/) | You can streamline your work by selecting and moving multiple tasks. |

## Constraints

**A work item must be in the scope of a box**  
Jira work items have to be added to the scope of a box. The scope of a box can be changed on the [Work items from Jira](/cms_trial/space/SPM/1918634319/Populate+a+box+with+work+items+from+Jira/) page (box configuration).

**To be visible as a card on the Board**

[Unmapped block: nestedExpand]