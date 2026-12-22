# Cloning and importing problems

Exception when trying to create JIRA issue project key

The most common reason for the cloning/import process to fail is related to **Jira Field Configuration.**

The "Required" fields must be changed to "Optional" when the App is cloning/importing the program.

Keep in mind the change of the Field Configuration scheme has to be applied to the target Jira project (the project issues get copied to).

Image — asset pipeline pending  
contentId-1918406270

We recommend creating a temporary scheme instead of changing an existing one. This way, other projects will not be affected. Then, when needed, you apply a "temporary" configuration to a project instead of changing an existing configuration (many projects may use that) to minimize the impact.

Image — asset pipeline pending  
contentId-1918406270

To make things easier, you may copy an existing configuration:

Image — asset pipeline pending  
View-Field-Configurations-partyzant2 (2).png

Name it to make things clear for other users:

Image — asset pipeline pending  
Copy-Field-Configuration-partyzant2.png

Click on the field configuration name and change all items to **"optional"** within it:

Image — asset pipeline pending  
View-Field-Configurations-partyzant2 (1).png

Image — asset pipeline pending  
contentId-1918406270

Add a new field configuration scheme:

Image — asset pipeline pending  
contentId-1918406270

Image — asset pipeline pending  
contentId-1918406270

Make sure that the correct field configuration is associated with the scheme:

Image — asset pipeline pending  
contentId-1918406270

Image — asset pipeline pending  
contentId-1918406270

Image — asset pipeline pending  
contentId-1918406270

Go to the Jira project that is added to the Box scope (the project Jira issues will be copied to):

Image — asset pipeline pending  
contentId-1918406270

Find the field configuration:

Image — asset pipeline pending  
contentId-1918406270

Change the scheme:

Image — asset pipeline pending  
contentId-1918406270

Image — asset pipeline pending  
contentId-1918406270

You can proceed with the cloning after changing the Field Configuration.