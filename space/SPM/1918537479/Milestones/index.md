# Milestones

## Milestones (old navigation)

Click to expand the guide

## Introduction

You can track project milestones using the **Infobar** section in the Gantt module. Navigate to the selected milestone by clicking on the "Target" icon next to the milestone on the list.

Image — asset pipeline pending  
contentId-1918537479

## Convert tasks to milestones

Milestones can be interpreted as:

- Markers of reaching an identifiable stage in any task or project.
- Software release life cycle states.

On the timeline, milestones are represented as diamonds.

Milestones represent a point in time - milestone duration is 0 days.

**Parent tasks cannot be converter to milestones.**

If a task has children in the task tree (WBS) it can't be converted into a milestone - scheduling mode interactions between parent/child would not be possible.

### Convert a single task to a milestone

To convert a single task to a milestone or vice versa, right-click on the selected task (on the task list) or use the ". . ." button in the vertical dialog.

You can also use [inline editing](/cms_trial/space/SPM/1918637324/Inline+edit/) to turn a task into a milestone.

Image — asset pipeline pending  
contentId-1918537479

#### Start/end date recalculation

During conversion, the task end date is set as the milestone date.

Before conversion:

Image — asset pipeline pending  
image-20250314-124708.png

After conversion:

Image — asset pipeline pending  
image-20250314-124735.png

### Convert multiple to milestones / tasks

Use the [multi-select](https://appfire.atlassian.net/wiki/spaces/DLP/pages/297572082) option to select a few tasks and milestones and right-click to **"Convert all to..."**:

- Milestone
- Task

When you select a milestone and a task and right-click **"Convert all to.. > Task"**:

- A milestone is converted to a task.
- A task remains unchanged because it is already a task.

Image — asset pipeline pending  
contentId-1918537479

### Convert [a task with one date](/cms_trial/space/SPM/1918538029/Task+dates/) to a milestone

When a task **with one date** (“Start Date” or “End Date”) is converted to a milestone, the “Start Date” becomes the same as the “End Date”.

Image — asset pipeline pending  
contentId-1918537479

## Create a basic task as a milestone

1. Click the **+**(plus icon) > **Create task**> **Basic task.**

   Image — asset pipeline pending  
   image-20250314-125001.png
2. Fill in the task information.

   Image — asset pipeline pending  
   image-20250314-125024.png
3. Activate the toggle switch.

   Image — asset pipeline pending  
   contentId-1918537479

## Milestone synchronization

You can synchronize milestone information using the "Label" field. When you convert a task to a milestone, the app will create a #milestone label:

Image — asset pipeline pending  
contentId-1918537479

Labels will be added or removed in the following scenarios:

- A task is converted into a milestone -> the #milestone label in Jira is added.
- A milestone is converted into a regular task -> the #milestone label in Jira is removed.
- A milestone is converted into a parent task -> the #milestone label in Jira is removed.

Note: Depends on field mapping.

## Milestone overview - Infobar

You can show the list of milestones using the Gantt's Infobar:

- Only milestones expanded on the Gantt chart are visible on the list.

Image — asset pipeline pending  
contentId-1918537479

- If a user wants to see only milestones from selected parent tasks, they need to expand those parent tasks and collapse parent tasks they are not interested in.
- If a user wants to see all the milestones in the program, they need to expand all of the tasks by clicking "Expand all" on a tree root column header.

  Image — asset pipeline pending  
  contentId-1918537479

## Dependencies vs milestones

See [the Dependencies vs milestones page](/cms_trial/space/SPM/1918537271/Dependencies+vs+milestones/) for more information.

## Milestones (new navigation)

Click to expand the guide

## Introduction

You can track project milestones using the **Infobar** section in the Gantt module. Navigate to the selected milestone by clicking on the "Target" icon next to the milestone on the list.

Image — asset pipeline pending  
Screenshot of the Milestones tab in the Infobar in the Gantt module.

## Convert tasks to milestones

Milestones can be interpreted as:

- Markers of reaching an identifiable stage in any task or project.
- Software release life cycle states.

On the timeline, milestones are represented as diamonds.

Milestones represent a point in time - milestone duration is 0 days.

**Parent tasks cannot be converted to milestones.**

If a task has children in the task tree (WBS) it can't be converted into a milestone - scheduling mode interactions between parent/child would not be possible.

### Convert a single task to a milestone

To convert a single task to a milestone or vice versa, right-click on the selected task (on the task list) or use the ". . ." button in the vertical dialog.

You can also use [inline editing](/cms_trial/space/SPM/1918637324/Inline+edit/) to turn a task into a milestone.

Image — asset pipeline pending  
Screenshot of the Convert to milestone option for a task in the Gantt module.

#### Start/end date recalculation

During conversion, the task end date is set as the milestone date.

Before conversion:

Image — asset pipeline pending  
image-20250314-124708.png

After conversion:

Image — asset pipeline pending  
image-20250314-124735.png

### Convert multiple to milestones / tasks

Use the [multi-select](/cms_trial/space/SPM/1918637506/Multiselect+(Gantt+module)/) option to select a few tasks and milestones and right-click to **"Convert all to..."**:

- Milestone
- Task

When you select a milestone and a task and right-click **"Convert all to.. > Task"**:

- A milestone is converted to a task.
- A task remains unchanged because it is already a task.

Image — asset pipeline pending  
Screenshot of the Convert all to option in the Gantt module.

### Convert [a task with one date](/cms_trial/space/SPM/1918538029/Task+dates/) to a milestone

When a task **with one date** (“Start Date” or “End Date”) is converted to a milestone, the “Start Date” becomes the same as the “End Date”.

## Create a BigPicture task as a milestone

1. Click **Tasks** > **Create task**> **BigPicture task.**
2. Fill in the task information.
3. Activate the **Create as a milestone** toggle switch.

Image — asset pipeline pending  
Screenshot of creating a BigPicture task as a milestone in the Gantt module.

## Milestone synchronization

You can synchronize milestone information using the "Label" field. When you convert a task to a milestone, the app will create a #milestone label:

Image — asset pipeline pending  
contentId-1918537479

Labels will be added or removed in the following scenarios:

- A work item is converted into a milestone -> the #milestone label in Jira is added.
- A milestone is converted into a regular task -> the #milestone label in Jira is removed.
- A milestone is converted into a parent task -> the #milestone label in Jira is removed.

Note: Depends on field mapping.

## Milestone overview - Infobar

You can show the list of milestones using the Gantt's Infobar:

- Only milestones expanded on the Gantt chart are visible on the list.

- If a user wants to see only milestones from selected parent tasks, they need to expand those parent tasks and collapse the parent tasks they are not interested in.
- If a user wants to see all the milestones in the program, they need to expand all tasks by clicking "Expand all" on the tree root column header.

  Image — asset pipeline pending  
  Screenshot of the Expand all icon on the Summary column in the Gantt module.

## Dependencies vs milestones

See [the Dependencies vs milestones page](/cms_trial/space/SPM/1918537271/Dependencies+vs+milestones/) for more information.