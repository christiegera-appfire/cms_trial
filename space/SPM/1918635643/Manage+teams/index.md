# Manage teams

## Team attributes

Team codes are used to identify teams assigned to tasks by the BigPicture modules and, when synchronized, by Jira. A **team code** is not case-sensitive but will always be saved and displayed in capital letters.

Each created team has a unique team code, which you need to specify when creating a new team.

### Configuration

Depending on [resources configuration](/cms_trial/space/SPM/1918764262/Resource+management/), a team code is stored as one of the following fields:

- Labels type
- Select list (single choice type)
- None (not synchronized)

You can use these fields in your JQL to create quick filters or a Jira board dedicated to a specific team.

![teams-code-color.png](/cms_trial/assets/0246ac29-6eb4-4b46-91b7-681c11d76316.png)

Team codes are usually displayed next to the team name. For example, when you switch to the **Team** **view** in the Resources module, the team code is displayed next to each team name and in the task details dialog.

### Labels

Labels are very convenient but prone to typos. BigPicture can automatically generate labels while you're assigning a team. The team code used as a label has the following format: **team#TEAMCODE**.

For example, Team Saphire uses the "SAPH" team code. The team label is added when you assign the team to a task.

![Screenshot of a Jira issue page with the team label field.](/cms_trial/assets/87f5b4b8-86c0-4afe-8984-6eaa36392d92.png)

### Select list

**Select list** fields require you to predefine available options. When you use the **Select list** type field, only the TEAMCODE is used.

In the example below, the custom field labeled **Team code custom field** is populated with the Quality Assurance Team's code (QA).

![Screenshot of a Jira issue page with the Select list type field.](/cms_trial/assets/ac6368c9-b65f-4922-8a32-ff0d29eb4874.png)

### Team board link

Team assignment **is NOT** synchronized with Jira.

Use the **board link** to specify which Jira boards your teams use. This way, BigPicture can automatically create sprints on that board when you add a new synchronized box.

To learn more about synchronization, see the [the Work items from Jira](/cms_trial/space/SPM/1918766444/Work+items+from+Jira+elements+and+actions/).

![teams-board.png](/cms_trial/assets/6c393cf5-cb9e-4438-a7e9-9aeb63c4a3b7.png)

#### Add Jira board link

To add a Jira board link to a selected team:

1. Go to the **Teams module** in BigPicture.
2. Click the team to expand the **Details** sidebar.
3. Go to the **Details** tab.
4. Select a Jira board from the drop-down menu. The drop-down shows a list of previously created [Jira Scrum boards](https://support.atlassian.com/jira-software-cloud/docs/create-a-board/).

   ![Screenshot of all Jira boards.](/cms_trial/assets/ca53eed0-ae80-4d21-a96c-42a423cf44b1.png)
5. Click **Save**.