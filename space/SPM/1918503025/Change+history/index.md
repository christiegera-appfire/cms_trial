# Change history

## Introduction

The **change history**tab displays the **history of scheduling changes for that task.** Changes that affect the start date, end date, and duration of the task are logged. It does not matter if the change was made in the Gantt module, elsewhere in BitPicture, or in Jira/Trello.

Image — asset pipeline pending  
contentId-1918503025

---

## Task details view

You can also open the panel directly from the task details view.

1. Click on a task on the Gantt timeline.
2. Click "**See changes**".

   Image — asset pipeline pending  
   image-20250314-121707.png

## Recorded information

- The date the change occurred
- The reason for the change
- The author of the change

| **Item** | **Description** |
| --- | --- |
| Expand arrow | Image — asset pipeline pending contentId-1918503025  In the expanded state you can see the **archival data of the task**  Image — asset pipeline pending contentId-1918503025 |
| Change reason | The following changes are recorded:   - New start/end date was set - Task was moved - Task was converted to a milestone - Task structure was changed - Dependency was added - Scheduling mode was changed   Image — asset pipeline pending contentId-1918503025 |
| Change Author | Image — asset pipeline pending contentId-1918503025 |
| Date of change | When the modification took place  Image — asset pipeline pending contentId-1918503025 |
| Number of changes | Image — asset pipeline pending contentId-1918503025  When you move a parent task, all its children are also moved. All changes are logged:  Image — asset pipeline pending contentId-1918503025  **Changes affecting other Boxes -** a task can be in multiple Boxes. When you move a task, it is moved in all Boxes it is in. The change log reflects that.  Image — asset pipeline pending contentId-1918503025 |

## Filters

Narrow down the list by using the **search** function or the **date range** filter.

### Search

Only a simple text search is available.

The following fields are checked:

- Summary
- Issue key

Image — asset pipeline pending  
contentId-1918503025

 The search results include:

- Changes made directly to a task.

  Image — asset pipeline pending  
  image-20250314-121816.png
- Changes that are a result of other task modifications (such as a move of a parent in the structure).

  Image — asset pipeline pending  
  image-20250314-121854.png

  Results that do not match the search are hidden.

  Image — asset pipeline pending  
  image-20250314-121926.png

### Date range

Narrow down the list based on when a change took place:

Image — asset pipeline pending  
contentId-1918503025

## Snipe to task

For more information, check [the Filters page](https://appfire.atlassian.net/wiki/spaces/SPMDRAFT/pages/1793328307/Filters#Snipe-to-task).

## Refresh button

Use the **refresh** button to reload the info in the tab.

Image — asset pipeline pending  
contentId-1918503025

 Any new changes are marked as 'new'.

Image — asset pipeline pending  
contentId-1918503025

---

## Constraints

### Scenario mode

Changes made in [scenario mode](https://appfire.atlassian.net/wiki/spaces/DLP/pages/297668364) are not logged until a scenario is merged into the live version.

### Log

The change log contains data from the last **30 days**.

### Number of listed changes

Change log displays up to **80 positions**.

To find a change that is not visible, use the search function.

### Number of change items (within a change)

Change log displays up to **30 task details** associated with a given change.

Use the search function to narrow down the results and see information on a given task.

---

## Save issue changes to Jira Cloud issue comments

Depending on [app configuration](https://appfire.atlassian.net/wiki/spaces/DLP/pages/298387307), changes made to issues are also listed as issue comments in Jira.

---

## Send 'Issue Updated' notification after task changes

You can receive notifications whenever any changes are introduced to a task. The App Admin can enable this option under the **Additional task settings** on the **App Configuration** > **General** > **Fields** page.

---

## OKR notifications

Set up the [OKR notifications](/cms_trial/space/SPM/1918832829/OKR+Notifications/) to receive emails whenever any of your OKRs require an update.