# Staging (migration between instances of the same type)

Follow the steps below only if the staging environment is the same as the production environment.

- Cloud → Cloud

## Steps overview

Before proceeding, read the instructions carefully and copy all steps to the clipboard to keep it on hand.

1. Create application backup (production environment).
2. Create Jira backup (production environment).
3. Restore Jira backup on a staging environment.
4. Install the application on a staging environment.
5. Restore application backup on a staging environment.

### Step 1 - Create a BigPicture backup and download it

In this part, you need to create a BigPicture backup and download it:

1. Go to **BigPicture App configuration** > **Advanced** > **Database dumps.**

   Image — asset pipeline pending  
   Screenshot of the App configuration page.
2. Click the **New dump** button.
3. Add a description.
4. To confirm, click the **Create dump** button.

   Image — asset pipeline pending  
   Screenshot of the new database dump creation.
5. You can track the progress:

   Image — asset pipeline pending  
   Screenshot of the database dump creation process.
6. The new database dump should appear at the top of the list of backups.
7. Press the **Download**button to save the backup file to the disk (if you don't see the item on the list, refresh the page).

### Step 2 - Create a Jira backup and download it

Go to **System** > **Backup Manager** >**Create backup for cloud.**

Image — asset pipeline pending  
Screenshot of the Backup Manager section in the Jira System settings.

### Step 3 - Restore Jira backup on a staging environment

Go to **System** > **Restore System** >**Import data**(import the Jira backup file).

Image — asset pipeline pending  
Screenshot of the Restore System section in the Jira System settings.

### Step 4 - Install BigPicture on a staging environment

1. Go to **Jira Apps** > **Find new apps**.
2. Search for the **BigPicture** plugin.

### Step 5 - Restore BigPicture backup on a staging environment

1. Go to **BigPicture App configuration** > **Advanced** > **Database dumps.**
2. Click **Import**.
3. Upload the app database dump.

   Image — asset pipeline pending  
   Screenshot of the App configuration page.
4. Press the **Restore**button in the line with the backup name.

   Image — asset pipeline pending  
   Screenshot of the restoring the App database on the App configuration page.
5. Confirm the next step by selecting **Migrating between instances,** **e.g., production to staging,** and press the **Next**button.

   Image — asset pipeline pending  
   Screenshot of Database dump restore info panel.
6. Check the confirmation box and press the **Next**button.

   Image — asset pipeline pending  
   Screenshot of Dump restore info panel.
7. Confirm the operation by entering the word **RESTORE** and clicking the **Restore**button.

   If the app instance is not new and some work has already been done, this work will be overwritten! The app will automatically dump its current state before restoring it (so the process can be reversed).

   Image — asset pipeline pending  
   Screenshot of confirming the database dump restore.
8. The database recovery process will start.  
   After the recovery process, the migration from one instance to another is over. You can then go to the BigPicture application and verify the data's correctness.

   Image — asset pipeline pending  
   Screenshot of the database recovery process.

## Additional information

### Instance status after restore

Any integration instances after the restore operation will be in a ‘not operational’ state.  
This mechanism prevents a situation where two applications make changes in the same integration instance simultaneously.

To activate selected integrations:

1. Go to **App Configuration** > **Integrations** > **Connections**.
2. Move the switch in the **Active** column.

   Image — asset pipeline pending  
   Screenshot of Connections panel in the BigPicture Advanced configuration.