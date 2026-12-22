# Configuring Project Permissions for Project Role (atlassian-addons-project-access)

## Purpose

This page aims to make sure 📁 `Report-info| _parentId = 975380507 | source = @self`

​ is correctly functioning with your Jira projects.

This guide is applicable to all Jira project types.

## Answer

To ensure

[Unmapped macro: report-info — no content to fall back on]

is functioning correctly, please ensure the Project Role (*atlassian-addons-project-access*) has all permissions for Jira projects.

1. Locate **Projects** and open the Project desired to configure the Permissions.
2. In the sidebar, click **Project Settings >** **Permissions**.
3. Ensure that the *atlassian-addons-project-access* roleis granted with all permissions.  
   If not, edit the permission scheme and add the role.

   A working example:

Image — asset pipeline pending  
Project permissions configuration screen showing project role assignments.