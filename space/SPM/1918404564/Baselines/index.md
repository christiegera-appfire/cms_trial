# Baselines

To assess the performance of your project over time, you can set Baselines and track deviations from your initial schedule.

The Baselines can be synchronized with Jira ([baseline fields](/cms_trial/space/SPM/1918702233/Baseline+start%2Fend+date+fields/) require Jira Admin permissions), and the synced fields can be added to Column views or as fields to the Task / Risk Cards.

You can create and delete Baselines for all the tasks in the box's scope or for selected tasks only. They are displayed as bold lines, showing the task's position at the time the Baseline is created.

## Baseline versioning

There can only be one current baseline for a specific task, but you can create up to 20 baseline history records per box to compare them with the current one or to restore them. A baseline history record is a snapshot of all the baselines set in a box: the start and end date of each baseline and the lack of a baseline for specific tasks. Keeping multiple baseline versions can be useful for comparing planning objectives that may have changed during a project: the first scheduled plan can be compared with the next accepted changes and the current plan.

You can create and delete Baselines for all the tasks in the box's scope or for selected tasks only.

Image — asset pipeline pending  
Baseline drop-down menu

## Viewing Baselines

To display Baselines on the timeline, go to **View** → **Show** → **Baselines**.

## Baseline fields in Column Views and Task/Risk Cards

You can store tasks' Baselines as a Date Picker or Date Time Picker field type. As you can connect with different tools, we recommend using the 'Baseline Start date' and 'Baseline End date' **built-in** fields to show the baselines from all connected platforms in a single column.

Image — asset pipeline pending  
Adding a Baseline column

## Creating and Deleting Task Baselines

Baselines work for tasks with start and end dates; they CANNOT be created for tasks with only one date.

### Permissions

For information about the baseline related permissions, check the [Box-level permissions](/cms_trial/space/SPM/1918797447/Box-level+permissions/) page.

### Task Baseline Creation

Once your schedule is ready, you can create a Baseline schedule or, in other words, Baselines for all tasks shown in the issue list (WBS). Alternatively, you can create a Baseline by editing the synchronized fields directly.

To create Baselines, go to **Data** → **Baselines** → **Create** or **Delete**.

Image — asset pipeline pending  
Baseline drop-down-menu

### All items

Image — asset pipeline pending  
Baselines drop-down menu, create option

### Single item

To create or delete a Baseline for selected tasks only, right-click on the task or use the vertical menu that appears when you select the task. Remember to enable Baselines afterward.

Image — asset pipeline pending  
Baselines colors