# Troubleshooting: I opened BigPicture and didn't see any boxes

## Problem

- A BigPicture user opens the app but doesn’t see any boxes.
- Or, a BigPicture user opens a box and only sees a subset of the boxes that are available.

## Solution

- In both scenarios, box Roles are assigned to users, granting the appropriate permissions to access the appropriate boxes in BigPicture.
- Who can solve the problem? app admin jira admin box admin
- Where to solve it? **Configuration** > **Security**

## Detailed steps

### Scenario 1: No boxes display

In the first example, an admin opens BigPicture through the Jira **Apps** menu and, instead of seeing boxes, the following page displays:

Image — asset pipeline pending  
A user opens BigPicture from the Apps menu.

Image — asset pipeline pending  
After opening the app, no Boxes display in BigPicture.

Use the following steps to grant the **box Admin** role to the admin.

1. From the **Overview** module, make sure the Home box is displayed.

   Image — asset pipeline pending  
   Display the Home box in the Overview module.
2. Select **Configuration** from the Module Switcher dropdown.

   Image — asset pipeline pending  
   Open the Module Switcher and select Configuration.
3. In the left-hand pane, select **Security** > **Security**.
4. In this example, assume the user is an admin and should have full access to all BigPicture boxes. Expand **box Admin** > **Users**.
5. In the **Users** dropdown, enter the first few letters of the admin’s name.
6. After locating the admin, enter a checkmark next to their name.

   Image — asset pipeline pending  
   Locate the admin in the Users dropdown and enter a checkmark next to their name.
7. When the admin reloads the *Overview* module, all boxes display.

   Image — asset pipeline pending  
   The admin now sees all Boxes in the Overview module.

The assigned user displays as a box Admin under the Home box. However, the user will not be displayed if you open the box Admin role for any sub-box. This is because box Roles are inherited.

### Scenario 2: Only one box displays

In the second example, a software company's product manager opens BigPicture from the Jira **Apps** menu and sees one box, but it’s not the one from their project. In the screenshot below, the Alpha box displays. However, Inventory Management is the box the Product Manager wants to work with.

Image — asset pipeline pending  
The only box that displays is Alpha.

Use the following steps to grant the box Editor role to the Product Manager for the Inventory Management box:

1. From the **Overview** module, make sure the Home box is displayed.

   Image — asset pipeline pending  
   Display the Inventory management box in the Overview module.
2. Select **Configuration** from the Module Switcher dropdown.
3. In the left-hand pane, select **Security** > **Security**.
4. In this example, expand **box Admin** > **Users**.
5. In the **Users** dropdown, enter the first few letters of the product manager’s name.
6. After locating the product manager, enter a checkmark next to their name.

   Image — asset pipeline pending  
   Locate the admin in the Users dropdown and enter a checkmark next to their name.
7. When the product manager reloads the *Overview* module, the Inventory Management box displays.

   Image — asset pipeline pending  
   image-20250417-192555.png

If the product manager should *not* have access to the Alpha box, open that box in the *Overview* module, go to **Configuration**, and remove their box Role for the Alpha box.

### Learn more

- [BigPicture security and permissions in Jira](/cms_trial/space/SPM/1918667044/BigPicture+security+and+permissions+in+Jira/)
- [Box security roles](/cms_trial/space/SPM/1918668158/Box+security+roles/)
- [Concept of a box](/cms_trial/space/SPM/1918404963/Concept+of+a+box/)
- [Box hierarchy](/cms_trial/space/SPM/1918535907/Box+hierarchy/)
- [Navigate between boxes (box switcher)](/cms_trial/space/SPM/1918667414/Navigate+between+boxes+(box+switcher)/)
- [Inheritance mode](/cms_trial/space/SPM/1918700886/Inheritance+mode/)