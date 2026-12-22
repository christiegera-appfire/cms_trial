# Scenarios

## About the scenario mode

The Scenarios feature is available in the **Gantt** and **Resources modules**. You can create unlimited private and public scenarios per box.

To find the optimal version of your plan, you have to consider multiple factors, such as risks and delays, and pay close attention to your resources' availability and workload.

With the Scenarios feature, you can easily test different variants of your plan, compare the results, and choose the best one.

See the video to learn more.

## Plan your work with scenarios

### Create a new scenario

1. In the Gantt or Resources module, click **Change scenario**.
2. Select **Create new scenario**.

Image — asset pipeline pending  
A dropdown menu under the Change Scenario button in the Gantt module.

1. On the **New scenario** modal:
2. 1. Add a scenario name.
   2. Customize color.
   3. Toggle scenario visibility (Private/Public).

Image — asset pipeline pending  
The New scenario modal in the Gantt module.

1. Click **Create**.

### Edit current scenario

1. Click **Change scenario** > **Edit details**.
2. On the modal, change the scenario name, color, and public/private visibility.

You can only edit the active scenario. To edit a different one, select it from the list first.

Image — asset pipeline pending  
gantt-manage-scenarios.png

### Change scenario visibility (private/public)

Private scenarios are visible only to the person who created them. Make a scenario public to share it with other users.

#### Method 1

1. Click **Change scenario** > **Edit details**.
2. On the scenario’s details modal, switch the toggle to make your scenario private or public.

#### Method 2

1. Click **Change scenario**.
2. On the dropdown, click the **eye icon** next to the scenario to make it private or public.

Image — asset pipeline pending  
An eye icon next to the scenario on the dropdown menu.

### Delete a scenario

This action can't be reversed.

To delete a scenario:

1. Click **Change scenario** > **Delete scenario**.
2. Confirm with the **Delete** button.

### Switch between scenarios

Click **Change scenario**, then select the scenario you want to switch to from the dropdown list. You can also select **Live** to exit the scenario mode and return to the live version of your project.

### Synchronize scenario changes with your live Jira project

When you create a scenario, changes to your tasks are synchronized with Jira or connected tools, such as Trello, only after merging. All changes made to tasks are stored in the Scenario history, and you can undo them.

### Undo scenario changes

The **Undo** operation appears when you switch to Scenario mode. If you have two tabs open (one in **Live** mode and another in **Scenario** **mode**), the Undo option is not available.

### Scenario history

The scenario history lets you track changes. The change counter tracks the number of changes introduced to the current scenario.

Image — asset pipeline pending  
Scenario changes counter.

To review those changes, click it. Alternatively, select **Scenario history** from the dropdown under the **Change scenario** button.

The **Scenario history** modal displays.

Image — asset pipeline pending  
Scenario history.

For each change, the following information displays in the history modal:

- Order of changes
- Key and summary — issue key and summary of the changed task
- Reason
- Result type
- Live—the actual (live) period mode or period
- Scenario—period mode and period change

## Changes supported by the scenario mode

All fields shown in the task modal are supported in both Gantt and Resources modules.

| **Change** | **Gantt module** | **Resources module** |
| --- | --- | --- |
| **Start date**  Updates made in task details or using the taskbar dragging or resizing action on the timeline. | ✅ | ✅ |
| **End date**  Updates made in task details or using the taskbar dragging or resizing action on the timeline. | ✅ | ✅ |
| **Scheduling mode**  Updates made in the task details dialog. | ✅ | ✅ |
| **Original estimate, Remaining estimate, Story points**  Updates made in the task details dialog. | ✅ | ✅ |
| **Contouring mode, Workload contour**  Updates made in the task details dialog. | ✅ | ✅ |
| **Summary**  Updates made in the task details dialog. | ✅ | ✅ |

## Merge changes to live

This action can't be reversed. Changes made in scenario mode are not in hte effect until you merge the scenario with the live version.

To compare scenarios, open a new window of your browser and set it to **Live**.

The **Merge to live** option synchronizes scenario changes with Jira or other connected tools, such as Trello.

### Method 1

Click the **Merge to live** optionnext to the **Change scenario** button.

Image — asset pipeline pending  
gantt-merge-scenario-live.png

**Method 2**

Select **Merge to live** from the dropdown under the **Change scenario** button.

**Method 3**

Click **Merge to live** on the **Scenario history** modal.

## Disabled options

When scenario mode is activated, some actions are disabled in the task’s context menu.

Image — asset pipeline pending  
Screenshot of disabled options when the scenario mode is in use in the Gantt module.