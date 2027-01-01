# Skill widget on Jira work item page

The Skill widget lets you assign skills (project roles) to the task directly on the Jira issue page.

![A screenshot of the Jira issue page featuring Skill widget.](/cms_trial/assets/ff6176d1-e345-4048-9cdc-84e717f1b089.png)

## Add and remove skills

To add or remove a skill from a task, click the **Required Skills** box. A drop-down list with all the defined skills will appear. Select the skill from the list to add it. To remove a skill, click the cross next to the skill in the Required Skills box.

![skill-widget-add-remove-skills.png](/cms_trial/assets/8fd9ea9a-b2ec-4657-a46e-9abb9172833a.png)

To define new skills, go to the **Administration** > **Resources** > **Individuals** page (requires the App Administrator security role).

## Find the Perfect Match

You can use the Skill widget to find the best matching assignee for your task.

1. Add the required skill (or skills) to the task.
2. Click the **Find the Perfect Match** option.
3. Select the assignee from the list.

![A screenshot featuring the Skill widget. Below the Required Skills box, the Find the Perfect Match option appears.](/cms_trial/assets/9b3d5a2d-99a2-4670-b398-61d2246a6695.png)

The widget can suggest up to five potential assignees and rank them by relevance: the first is the best match, the second is the second best, and so on.

With this feature, you can assign tasks to both individuals and teams. Once you select the assignee, you can always reassign a task to another individual or team.

The Find the Perfect Match feature uses linear regression (a statistical modeling method) to determine the best matches. Our statistical algorithm takes into consideration the following criteria:

- Skills needed to complete the task.
- Skills assigned to the individuals or team members.
- The Remaining capacity of the individuals or teams, which is the result of the effort mode set in the Resources module (Original estimate, Remaining estimate, or Story Points mode).

Skills are the highest weighting factor (about 80%) in finding the best matches, followed by the Remaining capacity (20%).

If you don’t have skills added to your resources, the Remaining capacity will be the only factor considered.