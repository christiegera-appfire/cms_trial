# OKR module permissions

## Overview

Permissions control what actions you or your teams can perform. By default, every user has full access to the OKR module.

**OKR permissions migration for older installations**

For installations created before November 28, 2025, OKR access was managed through Jira Global Permissions, which are no longer used for this purpose.

As of October 21, 2026, **existing users retain their OKR access, but group permissions must be reassigned manually** to the new BigPicture app-level roles.

An App Admin must reassign groups to ensure new members receive access and manually revoke individual permissions when users leave those groups.  
This change doesn't affect groups or teams used in the [OKR module advanced permissions](/cms_trial/space/SPM/1918767695/OKR+module+advanced+permissions/).

Access to the OKR module is based on:

- [App roles](/cms_trial/space/SPM/1918535770/App-level+permissions/) (**Administration** > **Security**):

  ![Screenshot of the App roles.](/cms_trial/assets/3939528b-edf3-4dda-9c32-73ea915a6b54.png)
- In-module permissions (**Administration** > **Security** > **OKR module permissions**):

  ![Screenshot of the OKR module permissions under BigPicture Security settings.](/cms_trial/assets/41193bcf-49b2-4f9f-b9b2-0258e986a200.png)

To learn more, see the video:

Video script

In this video, we'll explore how permissions work in the BigPicture OKR module and how you can control who can access, manage, and edit OKRs.

By configuring permissions, you can give your teams the access they need while keeping important settings under control.

First, there are two roles that determine access to the OKR module.

- The App OKR Admin role provides full access to the module, including managing settings and OKRs.

- The App OKR User role allows access to the module, but the available actions depend on in-module permissions.

Without either of these roles, you can't access the OKR module.

Now, let's explore in-module permissions, which you can find under the OKR module permissions tab. Remember that the App OKR Admin role overrides all in-module permissions, granting full module access except for Restricted OKRs.

Here, you can choose from five permission options, depending on how you want to manage access to OKRs and module settings.

- The first option is Full Access, which is selected by default. With this option, everyone with access to the OKR module can view, create, and edit OKRs, as well as change company settings.

- The next option is Global settings control. Everyone can still view, create, and edit OKRs, but only selected people can change OKR settings. This is useful when you want to restrict module configuration without limiting everyday OKR management.

- Next, we have Editing control. With this option, everyone can view OKRs and change the settings, but only selected people can create or edit OKRs. This helps you control who can manage OKR content while keeping the settings accessible.

- If you need more flexibility, select Global settings & editing control. This option combines the previous two settings, letting you manage editing and settings permissions separately. People without either permission can only view OKRs.

- Finally, let's explore Advanced setup, which gives you more detailed control over permissions.

Here, you can assign global roles to specific people or teams. By default, there are two roles: Admin and Viewer, but you can also create custom roles to match your organization's needs.

You can also choose which role is assigned to new people by default.

Another option is to enable OKR ownership-based roles. These provide additional permissions based on whether someone is an OKR Owner, Collaborator, or Team member.

Below, you'll find a permissions table where you can configure exactly what each role can do.

For example, you can decide who can create, edit, or delete OKRs, view progress dashboards, or manage module settings.

This setup is particularly useful when different teams need different levels of access.

That's all! You now know how to manage permissions in the BigPicture OKR module and control who can view, edit, and configure OKRs.

Don't forget to like this video and subscribe to the Appfire YouTube channel for more tutorials and product updates.

See you in the next video!

## Individual OKRs restrictions

Use the OKR restrictionto hide from view or limit edit access to specific Objectives and Key Results. By restricting individual OKRs, you can conceal them from unprivileged users.

Visit the [OKR restrictions (per OKR)](/cms_trial/space/SPM/1918864985/OKR+restrictions+(per+OKR)/) page to learn more.

## In-module user permissions

### OKR basic user permissions

OKR permissions are **global**—any changes you introduce also change the organization's settings.

OKR permissions are perfect for companies that want most of the users to have full access but need to restrict module setup or editing actions for some. Below, you can find a detailed description of all available options.

You can configure the OKR basic permissions on the **Administration** > **Security** > **OKR module permissions** page.

| **OKR module user permissions** |
| --- |
| **Full Access** | This is the default permission setting, where everyone can perform all actions in the app, including changing all global settings on the **Settings** page, without any restrictions. |
| **Global settings control** | Selecting this option lets you control who can configure the app. It is ideal when a specific person or group is responsible for managing the OKR process, allowing others to focus on the OKRs without worrying about setup.  Users with this permission can edit all settings and rearrange OKRs. Users without it can view the settings tab but cannot make any changes. |
| **Editing control** | This option lets users view OKRs without limiting access to settings, but it prevents them from editing the OKRs.  Users without this permission will be able to just view the OKRs and add new ones. |
| **Global settings & editing control** | With this option, you can combine the two setting types.  If a person or group is not added to the **Global settings permissions** or **Editing permissions** group, they will be a viewer, meaning they can only view OKRs but cannot edit, create, or set up anything. If they are added to one of these lists, they will receive the corresponding permissions:   - **Global settings permissions** - All users with this permission will be able to edit all settings and rearrange OKRs. Users without this permission will be able to see the settings tab, but they will not be able to change anything. - **Editing permissions** - All users with this permission will be able to edit all OKRs. Users without this permission will be able to just view the OKRs and add new ones. |
| **Advanced setup** | This option lets you define permissions for specific users or groups, create custom roles, and use OKR ownership-based roles to ensure alignment with the OKR process.  Visit [OKR advanced permissions](/cms_trial/space/SPM/1918767695/OKR+module+advanced+permissions/) to learn more. |

## Permissions precedence

- Only users who were explicitly set on Restricted OKRs can see and edit that OKR. The **App OKR Admin** role or in-module admin permission **does not grant** the ability to view or edit Restricted OKRs.
- Contextual permissions for Owners, Managers, and Collaborators do not override OKR restrictions.
- The **App OKR Admin** role overrides all in-module permissions, granting full module access (except for Restricted OKRs).
- If a user only has the **App OKR User** role without any Restrictions configured, their available actions will depend on their in-module permissions.
- To use the OKR module, a user needs either the **App OKR User** or the **App OKR Admin** role. Without either permission, they cannot access the module.