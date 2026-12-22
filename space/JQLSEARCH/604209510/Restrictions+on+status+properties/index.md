# Restrictions on status properties

Although the app has required permissions as described in [Global permissions](/cms_trial/space/JQLSEARCH/604209847/Global+permissions/) and [App permissions](/cms_trial/space/JQLSEARCH/604209961/App+permissions%C2%A0/), there could be status properties restricted to groups/roles/users. Ensure the app has all the permissions to view the issues for completing indexing.

## Restrictions for workflow properties

To check if there are restrictions applied to workflow properties:

1. Navigate to the project workflow.
2. Select a workflow and click **Edit**.
3. Click **View Properties** for the status. A list of properties displays.

   Image — asset pipeline pending  
   contentId-604209510
4. If there are any properties as shown below, there are restrictions applied at the status (here, the edit and comment permissions are only granted to group Development), which means the app doesn't have complete permissions. When you perform indexing, this workflow’s issues will not proceed with indexing.

   Image — asset pipeline pending  
   JSE-permissions-dev.png
5. To resolve this permission issue, add the Edit permission for the **projectrole** for **atlassian-addon-project-access**.

   Image — asset pipeline pending  
   JSE-permissions-atlassian.png
6. Contact our [support team](https://appf.re/support) to perform the indexing.