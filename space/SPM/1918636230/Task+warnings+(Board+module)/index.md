# Task warnings (Board module)

Task warnings indicate that you might want to take action. If inconsistencies are detected, task warnings will help you assess the situation and decide if and how you want to address them.

Image — asset pipeline pending  
board-module-main-view.png

## Warnings display

To see warnings, ensure the **Task warnings** option is active, as indicated by a checkmark.

Image — asset pipeline pending  
tasks-warning.png

Warning indications will be visible directly on task cards:

Image — asset pipeline pending  
task-warnings-lead.png

and in the panel on the right under **Warnings** (in a form of a list):

Image — asset pipeline pending  
board-warnings.png

## Warning causes

A warning indicates one of the following:

### The task period doesn't match the Box period

Image — asset pipeline pending  
board-warnings.png

### Assignee doesn't match the team

A given task has been assigned to a team, but the assignee is not a member of that team.

Image — asset pipeline pending  
image-20250401-140756.png

## Warning information

To see the warning information pop-up, click on the exclamation point, either directly on the task card or in the sidebar on the right.

Image — asset pipeline pending  
warning-icons.png

When you click the icon, a pop-up appears:

Image — asset pipeline pending  
task-warnings-align.png

Image — asset pipeline pending  
list-of-task-warnings.png

## Locating a task on the Board

Go to the warnings list in the right-hand sidebar and click the warning icon:

- BigPicture will take you to the task
- the task is selected (highlighted in blue)

Image — asset pipeline pending  
warning-highlighted.png

## Solutions

Warnings do not have to be resolved. They inform you of certain discrepancies that you might want to fix, but if you do nothing about them, the Board module will still function without problems.

After assessing the situation, you may decide what actions are appropriate.

**The task period doesn't match the Box period**

If existing scheduling rules don't allow the task to be moved, using the "Align task period"/ "Re-plan for a matching Box" buttons won't work. Strong dependencies between tasks or period mode can make simplified rescheduling impossible.

The Gantt module can help you assess the situation and make necessary adjustments.

The automatic adjustment functions as follows:

- If possible, the task period won't be changed.
- If needed, the task period will be modified to fit the Box - if the task period exceeds the Box duration, the task period will be shortened to fit the Box.
- a task is moved as little as possible - it is moved only as much as needed to fit the Box.

#### The "Align task period" button

When you click the "Align task period" button, the task duration is modified to match the Box the task is planned for.

**Case 1**

Click the exclamation mark icon. You will see the following pop-up:

Image — asset pipeline pending  
warning-highlighted-team.png

On Gantt chart:

Image — asset pipeline pending  
warning-on-gantt.png

Click the **Align task period** button:

Image — asset pipeline pending  
align-task-period.png

The task period will be changed, and the warning will disappear:

Image — asset pipeline pending  
warning-disappear.png

The task duration didn't change. The task has been moved as little as possible, so now it's at the very end of PI1.

Image — asset pipeline pending  
warning-p1.png

#### **Case 2**

The task period falls between PI1 and PI2.

Image — asset pipeline pending  
case-2.png

The following pop-up appears in the Board module:

Image — asset pipeline pending  
align-task-period-2.png

After clicking the **Align task period** button:

- the task has been moved
- task period didn't change

Image — asset pipeline pending  
resources-config.png

#### **Case 3**

Task duration exceeds the Box period (Iteration 3):

Image — asset pipeline pending  
case-3.png

The following pop-up appears in the Board module:

Image — asset pipeline pending  
align-task-period-case-3.png

After clicking the **Align task period** button:

- task period was adjusted to fit within the Iteration Box

Image — asset pipeline pending  
iteration-3.png

#### The "Re-plan for a matching Box" button

When you click the "Re-plan for a matching Box" button, the task is planned for a matching Box.

Click on the exclamation point. You will see the following pop-up:

Image — asset pipeline pending  
align-tasks-warning-icons.png

On the Gantt chart:

Image — asset pipeline pending  
period-match.png

Click the **Re-plan for a matching Box** button:

Image — asset pipeline pending  
replan.png

The task will be moved to a matching Box and the warning will disappear:

Image — asset pipeline pending  
training-log.png

On the Gantt chart you can see that the task was moved. The task duration hasn't changed:

Image — asset pipeline pending  
resource-config-migration.png

### Assignee doesn't match the team - Solutions

#### The **Plan for another team** button

If the assignee is already a member of a different team, you can easily assign the task to that team.

Image — asset pipeline pending  
assignee-match.png

Click on the exclamation mark icon:

Image — asset pipeline pending  
team-ios.png

Click the "Select team" drop-down. You will see the list of all the teams the assignee belongs to:

Image — asset pipeline pending  
team-ios-highlight.png

Select a team from the list and click the "**Plan for another team**" button to move the task to a different swimlane and change the team.

Image — asset pipeline pending  
plan-for-another-team-highlight.png

You can also always use the drag-and-drop mechanism to change team assignments.

Image — asset pipeline pending  
move-task-2.png

#### The "Go to Teams" button

If the assignee is not a member of any team, you will be able to easily go to the Teams module to manage team members.

Image — asset pipeline pending  
contentId-1918636230

Click on the exclamation point. Next, use the "Go to Teams" button to open the Teams module:

Image — asset pipeline pending  
go-to-team-button.png

Add the assignee to the team.

Image — asset pipeline pending  
new-member.png

## Warnings search functionality

The warnings list has its own search box. You can use the task summary and key to locate a task on the list and narrow down results.

Image — asset pipeline pending  
warning-search.png