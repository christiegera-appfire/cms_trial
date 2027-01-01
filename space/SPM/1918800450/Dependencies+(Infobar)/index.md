# Dependencies (Infobar)

## Dependencies (Inforbar) (old navigation)

## Overview

The [**Dependencies**](/cms_trial/space/SPM/1918536086/Dependencies/) section displays a list of task dependencies present in a given box and groups them:

- Correct dependencies (dependencies exist and affect scheduling properly).
- Broken dependencies (dependencies exist but they do not affect scheduling as they should, if at all).
- Non-scheduling dependencies (soft dependencies—dependencies that show task relationships but do not affect scheduling).

The Infobar sums up the dependencies in each category and displays the total on each group. That applies to dependencies that:

- Connect two tasks that both are in the scope of the current box.
- Connect one task that is in the scope of the current box and the other one that is in the scope of another box (for example, a cross-project dependency). Such a dependency is indicated with an out-of-view icon.

Image — asset pipeline pending  
The Ganttm module's Infobar, dependency section.

## Dependency details

Expand a dependency to see the following information:

- Source task
- Target task
- Task key
- Task dates
- Status
- Dependency type
- Dependency details
- [Lag time](/cms_trial/space/SPM/1918406747/Lag+time/) (if applicable)
- [ASAP](/cms_trial/space/SPM/1918764948/ASAP+mode/) (if applicable)

## Actions in the dependencies tab

### Search for tasks

The **search bar** lets you find a specific task (or tasks) whose dependencies you want to inspect.

You can narrow down the search results to show only those dependencies of the selected tasks that have the ASAP mode enabled or disabled.

Image — asset pipeline pending  
Search bar options in the Dependencies tab.

### Focus on source/target task

1. Click **More actions** (**…**) to open the context menu.
2. From the dropdown, select **Focus on source** or **Focus on target**.

The **Focus on** feature focuses the Gantt timeline on the source or target task of a selected dependency. The app adjusts the timeline and highlights the source or target task.

Only the tasks that belong to the scope of the current box can be focused.

### Edit dependency

1. Click **More actions** (**…**) to open the context menu.
2. From the dropdown, select **Edit**.

### Delete dependency

1. Click **More actions** (**…**) to open the context menu.
2. From the dropdown, select **Delete**.
3. Click **Delete** to confirm the action.

## Out-of-view dependencies

Out-of-view dependencies cannot be displayed on the Gant chart but are included on the dependency list. The out-of-view icon indicates the out-of-view tasks when one of the dependent tasks (source or target) is:

- in the scope of the current box
- not visible due to the active filters or search query

If the task is out of scope or filtered out, you cannot snipe to it, either.

## Dependencies (Inforbar) (new navigation)

## Overview

The [**Dependencies**](/cms_trial/space/SPM/1918536086/Dependencies/) section displays a list of task dependencies present in a given box and groups them:

- Correct dependencies (dependencies exist and affect scheduling properly).
- Broken dependencies (dependencies exist but they do not affect scheduling as they should, if at all).
- Non-scheduling dependencies (soft dependencies—dependencies that show task relationships but do not affect scheduling).

The Infobar sums up the dependencies in each category and displays the total on each group. That applies to dependencies that:

- Connect two tasks that both are in the scope of the current box.
- Connect one task that is in the scope of the current box and the other one that is in the scope of another box (for example, a cross-project dependency). Such a dependency is indicated with an out-of-view icon.

Image — asset pipeline pending  
gantt-dependencies-list.png

## Dependency details

Expand a dependency to see the following information:

- Source task
- Target task
- Task key
- Task dates
- Status
- Dependency type
- Dependency details
- [Lag time](/cms_trial/space/SPM/1918406747/Lag+time/) (if applicable)
- [ASAP](/cms_trial/space/SPM/1918764948/ASAP+mode/) (if applicable)

## Actions in the dependencies tab

### Search for tasks

The **search bar** lets you find a specific task (or tasks) whose dependencies you want to inspect.

You can narrow down the search results to show only those dependencies of the selected tasks that have the ASAP mode enabled or disabled.

Image — asset pipeline pending  
gantt-dependencies-actions.png

### Focus on source/target task

1. Click **More actions** (**…**) to open the context menu.
2. From the dropdown, select **Focus on source** or **Focus on target**.

The **Focus on** feature focuses the Gantt timeline on the source or target task of a selected dependency. The app adjusts the timeline and highlights the source or target task.

Only the tasks that belong to the scope of the current box can be focused.

The video presents the **Focus on task** feature.

Image — asset pipeline pending  
gantt-focus-on-source.png

### Edit dependency

1. Click **More actions** (**…**) to open the context menu.
2. From the dropdown, select **Edit**.

Image — asset pipeline pending  
dependency-edit-details.png

### Delete dependency

1. Click **More actions** (**…**) to open the context menu.
2. From the dropdown, select **Delete**.
3. Click **Delete** to confirm the action.

## Out-of-view dependencies

Out-of-view dependencies cannot be displayed on the Gant chart but are included on the dependency list. The out-of-view icon indicates the out-of-view tasks when one of the dependent tasks (source or target) is:

- in the scope of the current box
- not visible due to the active filters or search query

If the task is out of scope or filtered out, you cannot snipe to it, either.