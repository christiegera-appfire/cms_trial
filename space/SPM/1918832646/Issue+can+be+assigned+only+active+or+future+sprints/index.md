# Issue can be assigned only active or future sprints

Image — asset pipeline pending  
contentId-1918832646

You can't add issues to Jira sprints that are already closed.

If you have synchronized your sub-boxes (such as Iterations) with a Jira sprint field by assigning a task to a sub-box, you may inadvertently assign a task to a closed sprint.View the use case below to see how this situation may occur.

Image — asset pipeline pending  
contentId-1918832646

## Use case

You have a Program-type Box with Iteration sub-boxes in it.

Image — asset pipeline pending  
image2021-5-24\_10-22-15.png

In the OMEGA Program-type box configuration, you can see that Iterations (sub-boxes in the Program-type box) are **synchronized with Jira sprints**.

Image — asset pipeline pending  
image2021-5-24\_10-24-12.png

Sync works both ways:

- Assigning a task to a sprint automatically puts it in an appropriate Iteration Box;
- Assigning a task to an Iteration Box automatically assigns it to a Jira sprint.

So, for example, when you use the Board module to assign tasks to Boxes, even though the tasks are shown under Iteration 1 in the Board module, the app will return an error if Iteration 1 is synced with a closed sprint.

Image — asset pipeline pending  
image2021-5-24\_10-28-31.png

In this case, Iteration 1 is synced with a sprint that is already closed in Jira:

- On the one hand, Jira doesn't let you modify closed sprints (you can't add tasks to them);
- On the other hand, the app is trying to assign a task to a sprint because of your actions in the Board module.

Image — asset pipeline pending  
contentId-1918832646

Image — asset pipeline pending  
contentId-1918832646

### Closed sub-box status

Changing the box status to "Closed" is helpful after the associated sprint has been closed in Jira. The box color will change to green - the app won't let you assign a task to a closed box, and the Box status will be easy to see.

Image — asset pipeline pending  
contentId-1918832646

Image — asset pipeline pending  
contentId-1918832646

## Solutions

You have two ways of addressing the issue:

- Assign tasks to different sub-boxes (Iterations synced with sprints that aren't closed)
- Re-open the sprints → assign tasks to Iterations → close sprints after tasks have been successfully assigned.

### Assign tasks to boxes synced with sprints that are NOT "closed"

This is the recommended option. If a sprint has been closed in Jira, you probably don't want to associate new tasks with it. Assign tasks to sub-boxes (such as "Iterations") that are NOT "Closed."

Also, make sure that the sub-box status reflects the sprint status. Once you close a box, the app won't let you assign new tasks. This limits the chances of this error appearing.

**How do I know which tasks should be moved because they don't belong to a closed sprint?**

1. Check which boxes are synced with which sprints.
2. Check the Sprint Reports of closed sprints. Completed sprint issues that haven't been carried forward to the following sprint are listed on the report. Only those issues should be in a Box associated with a closed sprint. Other issues should not be added to a box.

Pick a sprint report to view:

Image — asset pipeline pending  
image2021-5-24\_11-32-44.png

Only those issues should be in a box synced with this sprint:

Image — asset pipeline pending  
image2021-5-24\_11-33-38.png

Move the tasks accordingly.

Image — asset pipeline pending  
image2021-5-24\_11-34-35.png

Then, clear the warning logwhen it appears.

### Re-open sprints

Technically, it is possible to re-open a sprint and make changes if you need to do it.

To view closed sprints, go to "Reports":

Image — asset pipeline pending  
contentId-1918832646

Select "Sprint Report: on the left:

Image — asset pipeline pending  
image2021-5-24\_10-43-20.png

To "Re-open" a sprint, use the button on the right:

Image — asset pipeline pending  
contentId-1918832646

Go back to the app → refresh → clear the log

Image — asset pipeline pending  
contentId-1918832646

Now, you can go back to Jira and close the sprint. The error won't appear again.