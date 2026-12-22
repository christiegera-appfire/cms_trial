# Use a Personal Access Token to authorize 7pace Timetracker for ADO Cloud

Use the following steps to authorize 7pace Timetracker using a personal access token:

1. Install 7pace Timetracker.

   Image — asset pipeline pending  
   7pace Timetracker installer with the Install button.
2. Specify where you want to store your data and click **Continue** to agree to the EULA.

   Image — asset pipeline pending  
   Installation options page with the Continue button.
3. Click **Authorize now**.

   Image — asset pipeline pending  
   7pace Timetracker prompting the user to authorize the application.
4. Open the *Authorize (Personal Access Token)* tab and then click the **Personal Access Token in DevOps User Settings** link. Note that 7pace Timetracker requires the following scopes:

   1. User Profile (read)
   2. Work Item (read & write)
   3. Identity (read)

   Image — asset pipeline pending  
   Authorization window showing the Personal Access Token tab and the link to Azure DevOps user settings.
5. Click the **+ New Token** button.
6. Enter a name for the new token, check the **Read** box under **Work Items**, and then click **Show all scopes** at the bottom of the page.

   Image — asset pipeline pending  
   Azure DevOps page for creating a new personal access token.
7. Scopes are listed in alphabetical order. Select the following permissions:

   1. **Identity** > **Read**
   2. **User Profile** > **Read**
8. Click **Create**.
9. Copy the token.

   Image — asset pipeline pending  
   Success window showing the newly created personal access token.
10. Close the token window.
11. Open the **Authorize 7pace Timetracker** browser window and paste the token.
12. Click **Authorize**.

    Image — asset pipeline pending  
    Authorization page with the personal access token entered and the Authorize button available.