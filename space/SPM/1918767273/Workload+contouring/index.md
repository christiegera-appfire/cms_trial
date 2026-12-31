# Workload contouring

## Workload distribution

You can change workload distribution for a given task. Workload contouring lets you specify how an assignee's effort is distributed across a task period.

App admins can set a default workload contouring mode for new box types, which can be overridden in a specific box.

Changing the box type or box configuration settings doesn't impact existing tasks - their workload contouring has to be manually changed in the Resources module.

### Workload contouring - box types

See the [Workload contouring](/cms_trial/space/SPM/1918831697/Set+workload+contouring+mode/) page to learn more about workload contouring in box type settings.

## Workload contouring modes

You can set a workload contouring mode of a task to:

- Flat
- Front-loaded
- Back-loaded
- Manual

The workload contouring aggregation matches the Resource’s module timeline aggregation, such as daily, weekly, monthly, etc.

![Resources module timeline aggregation matches workload contouring aggregation.](/cms_trial/assets/4b39e1f0-14b8-4019-b457-81ec93dae287.png)

### Auto flat mode

The **flat mode** means that if a task duration lasts for five days and the original estimate to complete the work is 20 hours, the assignee's effort is distributed evenly. For example, 20 hours spread over five days results in 4 hours of work per day. This mode is shown on the Gantt chart in the Resources panel. If you adjust the task duration, the effort will be reallocated evenly.

![workload-counturing.png](/cms_trial/assets/dd245a2c-7bf8-4d73-a041-5aea95e6651e.png)

### Auto front-loaded mode

In **front-loaded** mode, additional effort is progressively allocated from the task's start date. The assignee is assigned as many hours per day as their capacity permits (for example, 8 hours per day) until the total effort is fully distributed.

![workload-countouring-front-loaded.png](/cms_trial/assets/61276997-b3b4-4ba9-a35b-9442b5ef3ec0.png)

### Auto back-loaded mode

In the **back-loaded mode**, extra effort is gradually added, beginning at the task's end date. The assignee is assigned as many hours per day as their capacity allows (for example, 8 hours), going backward until the estimate is fully allocated.

![countouring-back-loaded.png](/cms_trial/assets/5eecab53-7d5f-4620-b6ae-97a9bfe22c50.png)

### Manual contouring mode

It can’t be enabled if the [effort mode](/cms_trial/space/SPM/1918764313/Effort+modes/) is set to story points.

You can manually adjust workload contouring by switching to manual mode. Once activated, you can manually spread the workload directly on the task details dialog box.

As you modify the workload, the original estimate will be updated accordingly. The remaining capacity for each resource is displayed below each field, allowing you to see how much capacity is available on a given day.

This feature offers flexibility and helps ensure you can achieve the desired allocation. For example, if you want to assign someone 7 hours of work each day while leaving 1 hour for miscellaneous tasks, you can easily manage that, even if they have multiple commitments.

See the video on how to manually adjust workload contour.

![workload-countouring-manual.png](/cms_trial/assets/976d67ed-8fe2-4da6-99c8-1bc1d10c7251.png)

## Edit workload contouring

Workload contouring can be edited only in the **manual** workload mode. Otherwise, it is calculated **automatically**.

To change the workload contouring mode for an individual existing task:

1. Go to the Resources module.
2. Make sure tasks are displayed on the grid.
3. Click a task to see a context menu and make adjustments.
4. To save changes, click outside of the dialog.

**Gantt module**

You can check and edit inline the workload inline in the Gantt module.

1. Go to the Gantt module.
2. Add the **Workload contouring mode** to the column view.

## Affected by

- When automatic workload contouring modes are selected, task effort distribution between specific days changes depending on the filters chosen in the Resource module. The algorithm is independent of filters.