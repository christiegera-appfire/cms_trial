# App-level permissions

App-level (or global) permissions determine access to the app and its pages, and the scope of actions users can perform within the app.

## Navigation and access

Only Jira and App Admins can access global security settings.

1. Click the **App settings** button.
2. Select **Administration** > **Security** from the dropdown.

![Screenshot of the Security tab under Administration.](/cms_trial/assets/709d48b0-7854-403c-913f-cc158d8c7289.png)

You are now on the **Administration** > **Security** page.

![Screenshot of the App roles.](/cms_trial/assets/80bcc510-66cd-4407-8cd2-83bfd121a2c7.png)

## App Security (page)

### Every user is the App Admin (toggle)

This toggle switch changes permissions in BigPicture only. It doesn't affect user permissions in Jira.

![Screenshot of the Every user is the App Admin toggle switch.](/cms_trial/assets/68fc289b-1053-4a80-a8d8-6a7ec51b708a.png)

#### Toggle switched ON

When enabled, every logged-in Jira user has the same administrative level of access, which includes:

- App Administration
- Boxes and their content (depending on Jira permissions and security settings).

When the **Every user is the App Admin** toggle is on, you can't assign global roles to individual users or Jira groups because all users have full access to manage the app and boxes.

Likewise, this toggle disables [box-level security settings](/cms_trial/space/SPM/1918797447/Box-level+permissions/) (security roles for [box types](/cms_trial/space/SPM/1918830000/Box+types/) are not affected).

| **App** ***Security*** **page** | **Box** ***Security*** **page** |
| --- | --- |
| Screenshot of the settings when the Every user is the App Admin toggle is enabled. | Box security page. The box-level security roles cannot be assigned due to the permissions for everyone option being active. |

The **Every user is the App Admin** option is useful for small teams or when you're testing the app. It helps you quickly see how things work. But in a live environment, you may need more advanced access controls to keep things secure.

The **Every user is the App Admin** option doesn't override Jira permission settings. If a user is not permitted to access a project in Jira, this option won't allow them to view it in BigPicture, either.

If you want your users to view and manage all boxes in BigPicture, ensure you have granted them the relevant permissions in Jira.

#### Toggle switched OFF

When the **Every user is the App Admin** option is disabled, Jira/App Admins can manage global role permissions on the **Administration** > **Security** page. The security settings on the **box configuration** > **Security** page are also enabled.

## App roles

The following security roles are available in BigPicture:

| **Role name** | **Description** |
| --- | --- |
| App Admin | Owns the entire application configuration and governance. Can access and manage any box. Grants full control over all settings, modules, and boxes, including permissions, structure, and data access. |
| App Financial Admin | Controls financial planning and management. Provides full access to create, edit, and manage financial data in the boxes they have access to. |
| App Financial Viewer | Provides read-only access to financial data. Allows visibility into budgets and financial metrics without the ability to modify them in the boxes they have access to. |
| App OKR Admin | Manages strategic objectives and key results. Allows creation, editing, and maintenance of OKRs across the organization. |
| App OKR User | Can view and edit Objectives and Key Results based on the permission settings of the OKR module. |
| App Priorities Admin | Manages prioritization frameworks and data. Allows configuration and maintenance of priorities used for planning and decision-making. |
| App Resource Admin | Manages organizational resources. Allows configuration of resources used across planning and execution. |
| App User | Has basic access to the App, which is dependent on the individual permissions given at box levels. |

**OKR permissions migration for older installations**

For installations created before November 28, 2025, OKR access was managed through Jira Global Permissions, which are no longer used for this purpose.

As of October 21, 2026, **existing users retain their OKR access, but group permissions must be reassigned manually** to the new BigPicture app-level roles.

An App Admin must reassign groups to ensure new members receive access and manually revoke individual permissions when users leave those groups.  
This change doesn't affect groups or teams used in the [OKR module advanced permissions](/cms_trial/space/SPM/1918767695/OKR+module+advanced+permissions/).

### App Admin

App Admins have full access to the *App Configuration,* *App Administration*, and every box and gadget. They can create new boxes and view and configure every existing box in the [box hierarchy](/cms_trial/space/SPM/1918535907/Box+hierarchy/).

- Jira Admins automatically get the App Admin role, but they do not show up in the App **Administration** > **Security** tab by default.
- Only Jira Admins and App Admins can give the App Admin role to others.
- Once a user is granted the App Admin role, they can set up the app and add other users to the App Admin role, even if they aren't Jira Admins.

When a Jira Admin grants someone the App Admin role, that user can manage the app and all boxes. Their name will appear under the App Admin role (**Administration** > **Security**) but not on the **box configuration** > **Security** pages.

| **App** ***Security*** **page** | **Box** ***Security*** **page** |
| --- | --- |
| App security page. | Box security page. |

### App User

The App User is the basic global role that allows Jira users to:

- See BigPicture under **Apps** in Jira
- Open BigPicture

Access to the app alone does not automatically grant access to individual boxes (even if the App User is permitted to view and/or manage a respective Jira project).

Important For that reason, to ensure users can benefit from using BigPicture, they must be granted:

- App User role in BigPicture
- project permissions in Jira
- a box-level security role to view/manage respective boxes
- BigPicture gadgets

Below, you can see how these permissions affect one another:

A Jira user was not assigned the App User role. As a result, they:

- Can't see BigPicture under Jira’s **Apps**

![A spalsh screen informing about insufficient permission to access BigPicture.](/cms_trial/assets/7d41a8dd-5e4e-4fbf-91e1-b9f54a35e9f9.png)

A Jira user was assigned the App User role, but not a box-level security role to any of the boxes. As a result, they:

- Can see BigPicture under Jira’s **Apps**
- Can open BigPicture
- Can't access any box data in BigPicture

![A spalsh screen informing about insufficient permission to see box data BigPicture.](/cms_trial/assets/ca67bad0-283b-47ec-8bec-2ef527cdf0d3.png)

### App Resource Admin

This role grants you access to and management of all resource-related pages within the app’s *Administration* section. The Resource Admin role builds upon the App User role, meaning that users with this role:

- Have basic access to the app but cannot access the *App Configuration.*
- Can access boxes based on individual box security settings (but they do not get access to all boxes like the App Admin).
- Are allowed to administer resource-related global configuration on the resource [Individual's details page](/cms_trial/space/SPM/1918637190/Individual%27s+details+page/) (including all its subpages).
- Can access the Administration page but not the Resources tab.

## Grant and manage global security roles

Global roles can be assigned to individual Jira users and Jira groups.

Jira and App Admins can grant global roles in BigPicture in the following ways:

1. On the *Security* page, find the security role you want to assign.
2. Click **Manage assignments** next to the role.

   ![Screenshot of the Manage assignments button.](/cms_trial/assets/aa8bd9ff-4558-44ba-98a4-ee3c1e2d241a.png)
3. From the dropdown, under **Users**, select a Jira user or multiple users in one go; if you want to add a Jira group or groups to a specific role, select them from the list under **Groups**.

   ![Screenshot of the Manage assignments window.](/cms_trial/assets/85339c68-de20-4eeb-a6b4-44cb342c7549.png)

The roles are assigned, and you don't need to confirm them with any additional buttons.

Alternatively:

1. Click the **+Assign role** button.
2. A dialog appears. Select whether you want to assign a user or a group.

   ![Screenshot of the Assign security role window.](/cms_trial/assets/f645f83d-0cb1-47a0-b727-7ae2416a2a58.png)

1. Next, select the global role from the list.

You can assign only one person or group at a time. To add more users and groups to the role, check the **Add another** box.

1. Click the **Save** button to finish the process.