# Column data aggregation methods

## Data aggregation in the column view

You can aggregate data on several different columns that display numeric data. Depending on the data field the column represents, not all methods are available. Aggregation methods roll up data from children and display the result on the parent.

You can aggregate all task types, including BigPicture tasks and milestones.

**Aggregation can be adjusted directly in the module views**

- Those changes are temporary and reversible (until you save them and update the view).
- Temporary changes made to your current view affect only you (other users don’t see them).
- Available options differ depending on the field.

![ggregation methods as seen in the Gantt module.](/cms_trial/assets/9a4e8f22-7a8e-4e3c-a253-5afa3abe1f8f.png)

### None

The **None** aggregation method means that no aggregation is applied to the data in that specific column. This setting essentially disables any type of summarization or consolidation of the data, and it leaves the raw, individual data values visible without any kind of calculation or combination.

When to use aggregation **None**:

- When you don't need to aggregate data but rather need to track individual values.
- When you want to maintain visibility into all individual elements.

In the example below, the **Duration Working Days** column displays the duration of the “Unstructured Features and Tasks” as is, based on its start and end dates.

![Screenshot of aggregating the Duration Working Days field by None in the Gantt module.](/cms_trial/assets/5f593ac5-4f86-46e8-aab3-1f97f9b49661.png)

### Minimum

The **Minimum** aggregation methodshows the smallest value in a parent column when multiple items or tasks are under consideration. This aggregation type helps to highlight the lowest or least significant value across a group of tasks, work items, or other data points.

When to use aggregation **Minimum**:

- When you want to find the smallest value in a set of data, such as the shortest time, the least amount of work, or the earliest deadline.
- It is useful for highlighting tasks that may require the least effort or that need to be completed first (in terms of due date or duration).

![Screenshot of aggregating the Duration Working Days field by Minimum in the Gantt module.](/cms_trial/assets/0aa7b480-f8c4-4902-a63f-3a60d35a0210.png)

### Maximum

The **Maximum** aggregation method shows the largest value in a column when there are multiple items, tasks, or work items in that column. This aggregation type helps you identify the highest or most significant value across a group of data points.

When to use aggregation **Maximum**:

- When you have tasks with different time or effort estimates, applying **Maximum** aggregation will show the task with the highest estimated time or effort.
- If you're tracking task progress, the **Maximum** aggregation can display the highest progress percentage, helping you see the most completed task.
- In cases where you are tracking deadlines, applying the **Maximum** aggregation will display the latest due date, indicating the task that has the farthest deadline.

![Screenshot of aggregating the Duration Working Days field by Maximum in the Gantt module.](/cms_trial/assets/6b2c8a1c-d7d0-4098-8c0d-bf6da5edba13.png)

### Sum

The **Sum** aggregation method addsup all the values in a column. This aggregation type lets you quickly calculate the total of a set of values for multiple tasks and their parent.

When to use aggregation **Sum**:

- When you want to calculate the total of any numeric values in a column, such as total effort, time spent, cost, duration, completion, or story points.
- It is particularly useful for reporting on cumulative metrics across multiple tasks or work items.

![Screenshot of aggregating the Duration Working Days field by Sum in the Gantt module.](/cms_trial/assets/68fdfd42-a6f2-4ba4-b845-68cd316492fb.png)

### Sum, without parent

The **Sum, without a parent** aggregation method, is a variation of the **Sum** aggregation. It adds the values of the child tasks or work items, but excludes the parent task from the calculation.

When to use aggregation **Sum, without parent**:

- When you are focused on the total of child tasks (for example, total effort, cost, or time) but do not want to include the parent's aggregated values.
- This aggregation method is helpful for granular insights into the lower-level work, without distorting the overall numbers with higher-level aggregations.

![Screenshot of aggregating the Duration Working Days field by Sum, without parent in the Gantt module.](/cms_trial/assets/4d2e46ad-28dd-4239-a238-2bac8810e361.png)

### Average

The **Average** aggregation method calculates the average (mean) value of a specific column across multiple tasks or work items. Instead of showing the sum of the values, it provides the average value for a set of tasks and their parent.

When to use aggregation **Average**:

- When you want to understand the average completion level, effort, or cost for tasks without focusing on extreme values.
- When you need a more balanced view of metrics, you can smooth out any large or small values that might skew the results.

![Screenshot of aggregating the Duration Working Days field by Average in the Gantt module.](/cms_trial/assets/e04635c5-6edf-472d-aa34-d3e91b4086c3.png)

### Average, without parent

The **Average, without parent** aggregation method, is a variation of the **Average** aggregation. It calculates the average value of child tasks or work items while excluding any parent tasks from the calculation.

This type of aggregation lets you focus on the average of the child tasks without considering the parent task's value, ensuring that only the individual task data is included.

When to use aggregation **Average, without parent**:

- When you want to calculate the average value of child tasks only and exclude the parent task's aggregated value from affecting the result.

![Screenshot of aggregating the Duration Working Days field by Average, without parent in the Gantt module.](/cms_trial/assets/8e64e1b2-943f-46f0-8e8c-132fc35dbc0b.png)

### Status categories in %

The **Status categories %** aggregation method is a specific aggregation type used to represent the distribution of tasks and their parent based on their status categories as percentages.

This type of aggregation shows how tasks are distributed across different status categories, such as **To Do**, **In Progress**, **Completed**, or any custom status categories defined in your project.

The result is presented as a percentage of tasks and the parent that falls into each status category, displayed in a **Lozenge** format. The data is shown even if you do not have the **Status** column added to your current view.

When to use aggregation **Status categories %**:

- This aggregation is ideal when you want to quickly see how tasks and a parent are progressing across different status categories.
- When you want to identify where tasks are stalled (for example, if a large percentage of items are still in the "To Do" category) and take action to move them forward.
- When you want to see how much work is completed, how much is in progress, and how much is still pending.

![Screenshot of aggregating the Duration Working Days field by Status categories in percent in the Gantt module.](/cms_trial/assets/c81aadc6-f57e-45d2-a7cd-bd90219ed92a.png)

### Children status categories

The **Children status categories** aggregation method is a specific aggregation type used to represent the distribution of tasks based on:

- status categories of the child tasks
- value under the specific column.

This aggregation type lets you see the distribution of child task statuses (for example, **To Do**, **In Progress**, **Completed**) without being influenced by the parent task status and value.

The result is presented as a sum of values of tasks that fall into each status category, displayed in a **Lozenge** format. The data is shown even if you do not have the **Status** column added to your current view.

When to use aggregation **Children** **status categories**:

- When you want to see the number of days, cost, story points, etc., that have remained in each category.

![Screenshot of aggregating the Duration Working Days field by Children status categories in the Gantt module.](/cms_trial/assets/cac67677-2aeb-47c4-b0bf-507c023ee28e.png)

### Children status categories in %

The **Children status categories %** aggregation method is a specific aggregation type used to represent the distribution of tasks excluding their parent based on their status categories as percentages.

This type of aggregation shows how tasks are distributed across different status categories, such as **To Do**, **In Progress**, **Completed**, or any custom status categories defined in your project.

The result is presented as a percentage of tasks that fall into each status category, displayed in a **Lozenge** format. The data is shown even if you do not have the **Status** column added to your current view.

When to use aggregation **Children** **status categories**:

- When you need a percentage-based overview of how child tasks are spread across different statuses.
- When managing a large project with multiple tasks and subtasks, this aggregation gives a quick view of the number of child tasks in each status, which helps to track progress.
- This aggregation type helps you identify if a high percentage of child tasks are stuck in a particular status, like "To Do" or "In Progress", which may indicate delays or bottlenecks.

![Screenshot of aggregating the Duration Working Days field by Children status categories in percentin the Gantt module.](/cms_trial/assets/38c8ee81-ad62-4c01-b93a-5685e369bb61.png)