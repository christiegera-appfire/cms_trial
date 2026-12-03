# Create new team based on Jira group

Box editors and admins can create a team based on a Jira group:

1. Select **Teams** in the Teams module.
2. Select **Create new**, and then **Team based on Jira group**.

   ![teams-based-on-jira.png](/cms_trial/assets/caa8f008-c376-4684-890b-e423279cf5bf.png)
3. Fill in the team details (required fields are marked with a red asterisk).
4. When ready, click **Create**.

   ![create-jira.png](/cms_trial/assets/278914ab-8dd0-4861-834d-470a9ff1e2b9.png)
5. The indicator of a team being based on a Jira group is displayed next to the team name.

   ![team-list.png](/cms_trial/assets/88db247c-033d-4651-ac67-2bb6c6048343.png)

## Membership period

The membership period has only a start date with no specified end date.

## Synchronization

The synchronization has to be manually triggered.

Changes made in a Jira group, such as adding or removing members, are reflected in BigPicture after the synchronization.

### Manually triggered

You can manually initiate the synchronization at any point.

The synchronization is performed only for the box you are in. The team is not updated in other boxes (boxes that inherited the team)

To initiate the synchronization:

1. Click the **Synchronize** button at the top menu in the Teams module.

   ![synchronize-teams.png](/cms_trial/assets/25e66ba1-af7d-4cd9-9b36-77f80ed77f5a.png)
2. To confirm, click **Synchronize**.

   ![synchronization-of-teams.png](/cms_trial/assets/e2209abd-3bba-4297-8702-1b7ab1ec4564.png)

## Assign an existing team to a box

You can allocate a team to upper and lower-level boxes. If you want the team to be used in multiple boxes, you can create it in the **Home (root)** box and assign it to lower-level boxes.

## Duplicate teams

You can duplicate a team based on a Jira group.

## Availability

The initial availability of all team members is set to 100%.

To change the availability of a team member:

1. Click on a team to open the **Details** panel.
2. Under the **Members** tab, select a member by clicking on their name.
3. Enter the new values:

   1. Start date
   2. Availability
4. Click the **plus +** icon to confirm.
5. The new membership is visible on the list.

The video presents how to change availability for a team member.

When you go back to the overview of team members, you see only the currently applicable memberships. Any memberships that have a future start date won't be listed until they are current.

## Limitations

### Existing teams

Existing teams based on members cannot be synchronized with a Jira group. This option is available only during the creation process.

### Single-use

If you have already created a team based on a Jira group, **you can't create another team based on the same Jira group**.

You can duplicate a team or assign an existing team to upper/lower level boxes.

### Mixed membership

If a team is based on a Jira group, you can't add individual users to expand the team. The team is based on a Jira group only.

### Jira group assignement

You can't change the Jira group a team is based on. The field can't be edited.