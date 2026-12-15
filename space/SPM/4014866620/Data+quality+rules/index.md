# Data quality rules

The following data quality rules apply when you perform a data scan of your tasks in the **Gantt module** > **Infobar** > [**Data quality**](/cms_trial/space/SPM/4014211402/Data+quality+(Infobar)/) [tab](/cms_trial/space/SPM/4014211402/Data+quality+(Infobar)/).

| **Rule category** | **Rule** | **Rule definition** | **Suggested fix** |
| --- | --- | --- | --- |
|  | Missing Dates for Sprint Work | Work items assigned to a Sprint should have a Start Date and End Date. | Update work item with assigned Sprint dates. |
|  | Parent Dates Missing | If a child work item has a Start Date or End Date, its parent should also have dates. | Update parent Start/End Date. |
|  | Start Date Missing | Work that has started should have a Start Date. | Update task Start Date or move it back to an open status. |
|  | Sprint Outside PI Dates | A child Story's Sprint should fall within its parent Feature's Program Increment (PI). |  |
|  | Child Dates Outside Parent Dates | A child work item's dates should fall within its parent's date range. | Update child task dates according to its parent dates. |
|  | End Date Before Start Date | A task's End Date should not be earlier than its Start Date. | Swap the End/Start Dates. |
|  | Parent and Child Status Mismatch | A parent work item should not be **Not Started** if its child work has already started. | Change parent’s status to **In progress**. |
|  | Parent Not Done When Children Are Done | If all child work items are **Done** or **Closed**, the parent work item should also be **Done**. | Change parent’s status to **Done**. |
|  | Children Not Done When Parent Is Done | If a parent work item is **Done**, all of its child work should also be **Done**. | Change parent’s status to **In progress**. |
| Delivery risk | Dependency Dates Out of Order | If Task A blocks Task B, Task A's End Date should be earlier than Task B's Start Date. | Set Start Date of task B after End Date of task A. |
| OKR Status and End Date Mismatch | An OKR with a past End Date should be **Done** or **Canceled**. | Update End Date to be older than 30 days. |
| Overdue Work Not Done | The work should be **Done**, but its status is not **Done**. | Update or remove task End Date. |
| Incomplete Work in Completed Sprint | Work items in a completed Sprint should be **Done** or moved to another Sprint. |  |
| Plan completeness | In Progress Without Assignee | A task that is **In Progress** should have an Assignee. | Update an assignee to a reporter or to the last person who made the changes in the task. |