# Scope misconfiguration - corrupted scope

## Scope misconfiguration - corrupted scope (old navigation)

Once all the issues have been addressed, clear the log by clicking the "Clear log" button within the "Box warnings" dialog. Even if issues have been addressed, the dialog box won't disappear until the log has been cleared.

## Causes of scope misconfiguration

The error appears when the current [scope definition](/cms_trial/space/SPM/1918634319/Populate+a+box+with+work+items+from+Jira/) of a box can't be implemented because:

- A scope element (Jira project, filter, board) ceased to exist - JQL used to define box scope leads to a deleted item.
- A project included in the box scope has been archived.
- A Scope Owner lacks permission to access at least one of the scope elements.
- A Scope Owner is no longer active (the user account in the connected tool has been disabled).

This error can occur when:

1. Some permissions/settings have been changed in the external tool - the scope used to function properly, but now it is corrupted. For example, the Scope Owner user account has been disabled in Jira.
2. A scope element (Jira project, filter, board) has been deleted. Tasks from a deleted project are no longer displayed in modules. When you go to the scope definition, the problem will be indicated in red.

   Image — asset pipeline pending  
   contentId-1918832982
3. You are trying to define the scope of a box. If there are any problems, after clicking "Save," you will immediately see the message informing you that the scope has not been properly configured.

   Image — asset pipeline pending  
   contentId-1918832982
4. The user adds to a Box a new task (Jira issue) that the Scope Owner can't access (keep in mind, when you create a new task, for example, directly in Gantt, you always have to make sure the item will be created in the correct Jira project).

   Image — asset pipeline pending  
   contentId-1918832982

   Image — asset pipeline pending  
   contentId-1918832982
5. Permissions are missing in team-managed projects. There is no access to Jira Cloud issues with role-restricted permissions (this option is available for team-managed projects in Jira Clouds).

   Image — asset pipeline pending  
   contentId-1918832982

   Image — asset pipeline pending  
   contentId-1918832982

   If you decide to restrict an issue for specific roles, BigPicture will not be able to access such issues, and you will see them as "No access" items in the app.

   Image — asset pipeline pending  
   contentId-1918832982

   This situation happens because it is impossible to add an add-on to any project role (including BigPicture). We encourage you to [vote for the issue](https://jira.atlassian.com/browse/JRACLOUD-79918) we reported to Atlassian describing this inconvenience.

   Image — asset pipeline pending  
   contentId-1918832982
6. There are missing permissions on the issue security level (company-managed projects in Jira Cloud).   
   The warnings appear when trying to move tasks on the Gantt module (BigPicture is trying to change the "Start date" and "End date" fields).

   Image — asset pipeline pending  
   contentId-1918832982

   You can have trouble accessing specific issues in BigPicture as you will see "No access" items in scope.

   Image — asset pipeline pending  
   contentId-1918832982

   This situation can occur because single tasks might have a security level set. If the lock icon is red, the settings are active.

   Image — asset pipeline pending  
   contentId-1918832982

   Image — asset pipeline pending  
   contentId-1918832982

   It is recommended to make sure that proper permissions for add-ons are granted to a particular Issue Security Level: The "**atlassian-addons-project-access**" Project Role has to be added to the Security Level you are using.

   Image — asset pipeline pending  
   contentId-1918832982

## Automatic rules check

You can't access [box configuration](/cms_trial/space/SPM/1918666176/Box+configuration/) if a box is in 'Closed' [status](/cms_trial/space/SPM/1918829911/Box+lifecycle/).

Every box has a scope—it contains a collection of tasks from connected tools such as Jira and Trello. The box scope can be found in the box configuration under **Tasks** > **Scope definition**. To fix the problem, go to the box's scope definition and verify the automatic rules. Make sure that no invalid JQL has been used and that all added boards, filters, and projects still exist.

You can click the "scope settings" button to go directly to the scope definition.

Image — asset pipeline pending  
contentId-1918832982

When you go to the scope definition, the problem will be indicated in red.

Image — asset pipeline pending  
contentId-1918832982

If the incorrect box scope does not allow you to load the box/Program, you can access the box configuration from the Overview by clicking on the '…' on the right side.

## Scope Owner check

A box can only contain items the Scope Owner can access (viewing access is sufficient). If you try to add items the Scope Owner doesn't have access to, you won't be able to successfully save the scope.

Image — asset pipeline pending  
contentId-1918832982

A Scope Owner doesn't have to be an actual user added to the box in any capacity(doesn't have to be a Box Admin, Editor, or Viewer).

Permissions of the Scope Owner user account (within the external tool) are the basis for the sync of tasks. Tasks will be pulled into the scope of a box only if the Scope Owner can access them (at least as a viewer).

For example, Angela is the Scope Owner in the BigPicture demo (Jira server instance name) and selected the PI Planning project as the scope of the "PI Planning (Smart house project)" box. If there are tasks that Angela is not allowed to view in that project, those tasks can't be added to the scope of the box.

When connecting with Trello, you need to specify the Scope Owner for each connection. Once a connection is established, you cannot change the Scope Owner.

If you set up a Jira user account called "BigPicture" and this user has at least viewing access to all projects, you can easily always list them as the Scope Owner.

Keep in mind that there is no possibility of a person accidentally accessing or editing items they shouldn't (based on their Jira permissions).

A user can't use the App to see anything they can't already see in the connected tool (such as Jira) - those items will be [greyed out](/cms_trial/space/SPM/1918829579/Permissions/).

Suppose Jira permissions don't allow a user to see or edit an issue. In that case, they won't be able to do it using the app, as BigPicture and BigGantt allow users to perform only the actions they can perform in the connected tool. If a user has access only to half the issues in a box/Program, the other half will be marked as "No access".

## Scope misconfiguration - corrupted scope (new navigation)

Once all the issues have been addressed, clear the log by clicking the "Clear log" button within the "Box warnings" dialog. Even if issues have been addressed, the dialog box won't disappear until the log has been cleared.

## Causes of scope misconfiguration

The error appears when the current [work items from Jira](/cms_trial/space/SPM/1918634319/Populate+a+box+with+work+items+from+Jira/) of a box can't be implemented because:

- A chosen element (Jira project, filter, board) ceased to exist - JQL used to define box scope leads to a deleted item.
- A project included in the box scope has been archived.
- A Scope Owner lacks permission to access at least one of the scope elements.
- A Scope Owner is no longer active (the user account in the connected tool has been disabled).

This error can occur when:

1. Some permissions/settings have been changed in the external tool - the scope used to function properly, but now it is corrupted. For example, the Scope Owner user account has been disabled in Jira.
2. A scope element (Jira project, filter, board) has been deleted. Tasks from a deleted project are no longer displayed in modules. When you go to the scope definition, the problem will be indicated in red.
3. You are trying to define the scope of a box. If there are any problems, after clicking "Save," you will immediately see the message informing you that the scope has not been properly configured.
4. The user adds to a Box a new task (Jira issue) that the Scope Owner can't access (keep in mind, when you create a new task, for example, directly in Gantt, you always have to make sure the item will be created in the correct Jira project).
5. Permissions are missing in team-managed projects. There is no access to Jira Cloud issues with role-restricted permissions (this option is available for team-managed projects in Jira Clouds).

   Image — asset pipeline pending  
   contentId-1918832982

   Image — asset pipeline pending  
   contentId-1918832982

   If you decide to restrict an issue for specific roles, BigPicture will not be able to access such issues, and you will see them as "No access" items in the app.

   Image — asset pipeline pending  
   contentId-1918832982

   This situation happens because it is impossible to add an add-on to any project role (including BigPicture). We encourage you to [vote for the issue](https://jira.atlassian.com/browse/JRACLOUD-79918) we reported to Atlassian describing this inconvenience.

   Image — asset pipeline pending  
   contentId-1918832982
6. There are missing permissions on the issue security level (company-managed projects in Jira Cloud).   
   The warnings appear when trying to move tasks on the Gantt module (BigPicture is trying to change the "Start date" and "End date" fields).

   Image — asset pipeline pending  
   contentId-1918832982

   You can have trouble accessing specific issues in BigPicture as you will see "No access" items in scope.

   Image — asset pipeline pending  
   contentId-1918832982

   This situation can occur because single tasks might have a security level set. If the lock icon is red, the settings are active.

   Image — asset pipeline pending  
   contentId-1918832982

   Image — asset pipeline pending  
   contentId-1918832982

   It is recommended to make sure that proper permissions for add-ons are granted to a particular Issue Security Level: The "**atlassian-addons-project-access**" Project Role has to be added to the Security Level you are using.

   Image — asset pipeline pending  
   contentId-1918832982

## Automatic rules check

You can't access [box configuration](/cms_trial/space/SPM/1918666176/Box+configuration/) if a box is in 'Closed' [status](/cms_trial/space/SPM/1918829911/Box+lifecycle/).

Every box has a scope—it contains a collection of tasks from connected tools such as Jira and Trello. The box scope can be found in the box configuration under **Tasks** > **Work items from Jira**. To fix the problem, go to the box's scope definition and verify the automatic rules. Make sure that no invalid JQL has been used and that all added boards, filters, and projects still exist.

You can click the "scope settings" button to go directly to the Work items from Jira.

Image — asset pipeline pending  
contentId-1918832982

When you go to the scope definition, the problem will be indicated in red.

If the incorrect box scope does not allow you to load the box/Program, you can access the box configuration from the Overview by clicking on the '…' on the right side.

## Scope Owner check

A box can only contain items the Scope Owner can access (viewing access is sufficient). If you try to add items the Scope Owner doesn't have access to, you won't be able to successfully save the scope.

A Scope Owner doesn't have to be an actual user added to the box in any capacity(doesn't have to be a Box Admin, Editor, or Viewer).

Permissions of the Scope Owner user account (within the external tool) are the basis for the sync of tasks. Tasks will be pulled into the scope of a box only if the Scope Owner can access them (at least as a viewer).

For example, Angela is the Scope Owner in the BigPicture demo (Jira server instance name) and selected the PI Planning project as the scope of the "PI Planning (Smart house project)" box. If there are tasks that Angela is not allowed to view in that project, those tasks can't be added to the scope of the box.

When connecting with Trello, you need to specify the Scope Owner for each connection. Once a connection is established, you cannot change the Scope Owner.

If you set up a Jira user account called "BigPicture" and this user has at least viewing access to all projects, you can easily always list them as the Scope Owner.

Keep in mind that there is no possibility of a person accidentally accessing or editing items they shouldn't (based on their Jira permissions).

A user can't use the App to see anything they can't already see in the connected tool (such as Jira) - those items will be [greyed out](/cms_trial/space/SPM/1918829579/Permissions/).

Suppose Jira permissions don't allow a user to see or edit an issue. In that case, they won't be able to do it using the app, as BigPicture and BigGantt allow users to perform only the actions they can perform in the connected tool. If a user has access only to half the issues in a box/Program, the other half will be marked as "No access".