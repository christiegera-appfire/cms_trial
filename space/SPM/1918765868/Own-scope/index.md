# Own-scope

When the scope of a box is set to **own-scope**,the box scope has a separate task structure and serves as the base scope for sub-scopes. Automatic rules can sync it. Use it when you want to define and extend the scope of a box by selecting tasks from Jira and connected tools.

Box admins can define the automatic rules to pull in tasks (from Jira or connected tools) or view and erase them from the scope manually. The quickest way to set up the scope is to use the automatic rules.

Box configuration refers to the settings of a single, individual box. They are dependent on the box type settings. See the [Scope types](/cms_trial/space/SPM/1918766536/Scope+types/) page for more information.

In boxes with own-scope, you can select items from the list of available Jira boards, previously saved JQL filters, or Jira projects. You may also add elements representing versions, components, sprints, projects, and backlogs by selecting appropriate task types. Those items will be represented in the task hierarchy and can be used to organize the task structure.

Boxes of this scope type display aggregated status and time-tracking reports in the Overview module's Hierarchy mode.

Users with a box editor security role can impact the box scope by creating new tasks using the **+Add task** button (however, they can't access the scope definition settings).

See the screenshot![gantt-tasks.png](/cms_trial/assets/0c89e5ec-7332-4c72-bf90-df90c4ed2b40.png)

## Scope definition elements

### Scope of the context box

### If the box you're configuring has scope set to **Own**, you can modify the scope definition details at the top of the page. Screenshot of the Work items from Jira page.Scope of the sub-boxes

### Scope information of boxes nested under the box you are currently configuring can be found at the bottom part of the page: work-items.png You will be informed when a child box has its **Own** scope. The link in the message will take you directly to the configuration page for the relevant box scope. work-items-own.pngSwitch between levels of child boxes

### Use the arrows to switch between viewing the level of children and grandchildren of a given box. navigation-arrows.pngnavigation-arrows-2.pngBasic info and status of child boxes

You can check basic information about a sub-box and change its status directly from the scope configuration page of a box.

![basic-info-on-tasks.png](/cms_trial/assets/2484b63f-d157-41c9-8941-6d29c92c585d.png)

[unmapped inline: placeholder]

## Automatic rules

### Scope filters

If your tasks are already created in Jira, you can define the scope using the following filters:

- Spaces - select from the list of available Jira spaces
- Boards - select from the list of Jira boards created (Kanban and Scrum boards)
- Filters - select from the list of previously saved Jira filters

If you connect with Trello, you can only select Trello Boards.

![Screenshot of scope filters.](/cms_trial/assets/3c37e5da-3745-4c3e-bf8d-72b7b24ee26d.png)

#### Refresh search list

Use **Refresh search list** when you cannot find the space, board, or filters. After pressing the **Refresh search list** button, the screen is disabled for 5 seconds.

![Screenshot of the Refresh search list button.](/cms_trial/assets/43079902-c646-4c78-8a3e-25f83031e8f1.png)

#### Include all children recurringly

Enable this option to include all child work items at every level of the hierarchy in your box scope, even if they do not match the original scope criteria.

For example, if your selected Jira filter returns only epics, enabling this option also includes all their child work items, including nested sub-items.

![Screenshot of the Include all children recurringly option.](/cms_trial/assets/44c05074-955a-4664-acc4-9a35fbb5ce66.png)

### Scope owner

A Box can contain only the items that the **scope owner** can access (viewing access is sufficient).

If you try to add items that the scope owner can’t access, you won't save the scope successfully.

![Screenshot of the Scope Owner field.](/cms_trial/assets/db5d24a2-ac3e-41da-81b2-f0f3ab35e036.png)

A scope owner doesn't have to be an actual user added to the Box in any capacity(doesn't have to be a Box Admin, Editor, or Viewer). The permissions of the scope-owner user account in the external tool are the basis for task syncing. Tasks will be pulled into the scope of a Box only if the scope owner can access them (at least as a viewer).

See the example

For example, Angela is the scope owner in the BigPicture demo (Jira server instance name) and selected the PI Planning project as the scope of the **PI Planning (Smart house project)** box. If there are tasks Angela isn't allowed to view in that project, those tasks can't be added to the box's scope.

When connecting with tools such as Trello, specify the scope owner for each connection. You cannot change the scope owner once a connection is established.

Suppose you set up a Jira user account called "BigPicture," and this user has at least viewing access to all projects. In that case, you can easily always list them as the scope owner (there is no danger of box users getting access to things they shouldn't see - if a user can't view an issue in Jira, the item will be greyed out in the App). Users will never get access to Jira items they shouldn't view or modify. Suppose a user can't view and modify an item in the connected tool (because of insufficient permissions). In that case, they won't be able to do it using the App - BigPicture allows users to perform only the actions they can perform in the connected tool.

In general, user permissions should match (a user should have the same permissions in the BigPicture Boxes/Programs as they do in Jira).

### Additional filters for work items

Under the **Additional filters for work items** section, you further specify what exactly you want to see in a box. Only work items that match these criteria will appear in the box.

To narrow the scope, you can:

- Use labels
- Use JQL query

**Note**: This option applies only to Jira, as there is no JQL in Trello.

![Screenshot of the Additional filters for work items section on the Work items from Jira page.](/cms_trial/assets/e8485b87-b9a8-475c-8f49-d1b7e1d36063.png)

### OKR linked work

In addition to Jira projects, boards, or JQL filters, you can populate your box with Jira work items linked to the selected OKRs.

When you select OKRs, the linked Jira work items, with or without their child items, are automatically added or removed from the box scope as you link or unlink them.

This is especially useful when you practice goal setting across multiple teams, where Jira items are distributed across different projects.

![OKR linked work on the scope definition page.](/cms_trial/assets/97b6405c-5ed9-48e6-bf96-0fb5fcd440ee.png)

You can add only those work items to the box scope to which you were granted permission to see the OKRs.

#### Work item inclusion

Select one of the following options:

- **Direct links only** if you want to add only work items that are directly linked to a Key Result (for example, you want to see only Epics that you linked to KRs, but without stories or other sub-items under that Epic).
- **All child items** if you want to include all children that belong to the linked Jira work item (for example, an Epic with all its sub-items).

#### Strategic themes & Objectives

![Strategic themes and Objectives dropdown expanded.](/cms_trial/assets/54cde775-5d1c-4564-abda-6083cd8a13a4.png)

Select a Strategic theme or an Objective whose linked Jira work items you want to include in the scope of the box.

You can link Jira work items only to KRs and not directly to Objectives or Strategic Themes. When you select an Objective or Strategic Theme from the dropdown, it means that the Jira work items associated with the child KRs should also be included in the scope.

#### Key Results

Select a Key Result whose linked Jira work items you want to include in the scope of the box, and select one of the Work item inclusion options.

![Key Results dropdown expanded.](/cms_trial/assets/45cb7397-c463-483f-9cde-c84c30767e61.png)

## Manually added tasks

Tasks that do not match the automatic rules of scope definition (project/ board/ filter) are listed in the "manually added tasks" section.

This section remains hidden until needed - it is visible only when it contains at least one task.

![scope-definition-manually-added-tasks.png](/cms_trial/assets/99d70ff3-5fd3-4a7f-88b0-b5b4da2be9e0.png)

Manually added tasks do not fit the scope filter.

See the example

1. A user adds a new task using the "+" button in Gantt but creates a task in Project A, while the Box scope is defined as Project B:
2. A box has two sub-boxes with the scope type set to "Own." Sub-Box1 has the scope defined as Board 1 and sub-Box2 as Board 2. When a user moves a task from sub-Box 1 to sub-Box 2 using the Board module, the task will be added to the list of manually added tasks in sub-Box2.

The Box Admin can erase all the tasks in this section by clicking the "Eraser" icon.

Earlier versions of the App had a "Remove tasks, not in filter" feature, and all the tasks that **do NOT** fit the scope filters will be added to the "manually added task" list on this page.

See the example

For example, let's add risk to the 'PI Planning (Smart house project)' Box using the create task dialog, but instead of the PI Planning project, select a different one - Risk register:

![project-risk-register.png](/cms_trial/assets/dad24ad7-eff0-4c61-923a-978ba11e6675.png)

As a result, the risk is added to the board and appears in the Manually added tasks section:

![pi-planning-to-do.png](/cms_trial/assets/851faf2a-95fe-4f99-b052-09f161ceb2ae.png)![pi-planning-risk.png](/cms_trial/assets/1ad1b523-6e4d-4fc7-ab53-ee4b4a1bf4ad.png)

## Manually removed tasks

Manually removed task → task moved from one Box with scope type set to Own to another with the scope type also set to Own.

**Retired in BigPicture 8.5 and higher.**

## Task types

You can select which elements will be displayed as tasks and, when possible, synchronized with a connected tool (such as Jira).

Task types are added automatically when respective structure builders are activated. For example, enabling the Sprint structure builder will add the Sprint task.

Additional elements will be added as basic tasks (since they don't exist as Jira issues/Trello Cards - they must be added in some form to be part of the task structure).

You can add the following **Jira** task types to the scope:

- Project
- Version (Start date and Release date can be synchronized)

See the screenshot![tree-row.png](/cms_trial/assets/7e90a72e-8fbe-4a09-b6f4-578c233e4927.png)

- Agile Backlog
- Sprint (start date and end date of the Sprint can be synchronized)
- Component

**Note**:  
The 'Issues' Task Type is always automatically selected for Jira.

![advanced-configuration-issues.png](/cms_trial/assets/911673f3-8b24-4a03-9231-ec2e8bd5db31.png)

In the case of **Trello**, you can add the following:

- Cards
- Lists
- Check Items
- Boards
- Check Lists

See the example

You can display the Trello Lists just like any other task:

![contentId-1918765868](/cms_trial/assets/00f54cd7-feba-4702-90e5-d0154edbedb7.png)

Columns (such as Icon, Key, Summary, etc.) display information based on selected field types. Make sure your column views have been configured to meet your business needs.