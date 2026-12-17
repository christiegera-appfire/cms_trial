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

![A dropdown menu under the Change Scenario button in the Gantt module.](/cms_trial/assets/9621ad56-b0f0-456c-8d2b-3eb23e1e2f13.png)

1. On the **New scenario** modal:
2. 1. Add a scenario name.
   2. Customize color.
   3. Toggle scenario visibility (Private/Public).

![The New scenario modal in the Gantt module.](/cms_trial/assets/4b182fb3-8c37-424b-85ee-e51d2affe548.png)

1. Click **Create**.

### Edit current scenario

1. Click **Change scenario** > **Edit details**.
2. On the modal, change the scenario name, color, and public/private visibility.

You can only edit the active scenario. To edit a different one, select it from the list first.

![gantt-manage-scenarios.png](/cms_trial/assets/b9881cfb-8a3d-4f6f-88db-8d43c26ed883.png)

### Change scenario visibility (private/public)

Private scenarios are visible only to the person who created them. Make a scenario public to share it with other users.

#### Method 1

1. Click **Change scenario** > **Edit details**.
2. On the scenario’s details modal, switch the toggle to make your scenario private or public.

#### Method 2

1. Click **Change scenario**.
2. On the dropdown, click the **eye icon** next to the scenario to make it private or public.

![An eye icon next to the scenario on the dropdown menu.](/cms_trial/assets/97c648d2-05f5-4158-89e7-054668d2d343.png)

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

![Scenario changes counter.](/cms_trial/assets/fc61b085-7f7d-48a9-8d30-032b0e67b344.png)

To review those changes, click it. Alternatively, select **Scenario history** from the dropdown under the **Change scenario** button.

The **Scenario history** modal displays.

![Scenario history.](/cms_trial/assets/bd4987a8-0b42-468a-b9d9-12117d59e081.png)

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

![gantt-merge-scenario-live.png](/cms_trial/assets/959e63d3-c07b-41e9-b650-7168be183d28.png)

**Method 2**

Select **Merge to live** from the dropdown under the **Change scenario** button.

**Method 3**

Click **Merge to live** on the **Scenario history** modal.

## Disabled options

When scenario mode is activated, some actions are disabled in the task’s context menu.

![Screenshot of disabled options when the scenario mode is in use in the Gantt module.](/cms_trial/assets/1d8011a8-4abc-424f-b3d7-4ca8e52d1981.png)