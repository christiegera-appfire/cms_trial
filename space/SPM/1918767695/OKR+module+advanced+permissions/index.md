# OKR module advanced permissions

## Configure the advanced setup

**About this page**

This page describes features that are supported **only** in [**BigPicture Advanced**](/cms_trial/space/SPM/3451617346/BigPicture+Standard+vs+Advanced/). These features are not available in BigPicture Standard.

OKR advanced permissions are **global**—any changes you introduce also change the organization's settings.

To configure the OKR advanced permissions:

1. Go to the **Administration** > **Security** > **OKR module permissions** page.
2. Under **Advanced setup**, click **Configure advanced setup**.

   ![Screenshot of the Advanced setup option available in OKR module permissions.](/cms_trial/assets/f7ea1ef9-a13a-49f7-95f9-d0b2cb57f8b9.png)

If a user has an Admin role in the OKR module, they retain full admin access, even if they have another role assigned or are an OKR Owner, as long as they hold the Admin role.

![Screenshot of the Advanced setup for permissions in the OKR module.](/cms_trial/assets/712d9528-6f63-42ca-b694-5df8242897a6.png)

### Global roles

These roles serve as the foundation for your role setup. Global roles apply to all OKRs.

By default, there are two roles:

- **Admin** (role granting with full privileges)
- **Viewer** (role allowing only to view OKRs).

#### Default global role

The default role is set to Admin, but you can change this setting and assign the Viewer or a custom role to be the default one.

1. Click the **triple dots** (**…**) next to the role and select **Edit**.
2. Check the **Set as a default role** option.

![Setting a default global role.](/cms_trial/assets/123213c2-2c82-4c3e-87a5-b8c27cb7e035.png)

#### Custom global role

You can also create custom global roles and assign only very specific actions users are allowed to perform, such as deleting or commenting on OKR updates.

1. Click the **+Add a custom role** button.
2. **Name** the new role
3. Add users/teams to this role (now or later).
4. Optionally: Set the new role as the default one.

![Create new role screen on the permissions advanced setup page in the OKR module.](/cms_trial/assets/e89ed446-4428-4b6e-86dd-79b6639d4ed0.png)

Once a new global role is added, it will appear in the **Permissions** section, where you can select which permissions to include in the role.

### OKR ownership-based roles

These roles are important additions to the global roles that support the OKR process within the organization. When a global role is assigned, OKR Owners, Collaborators, or Team members are granted additional permissions to the OKRs to which they or their team is assigned.

For example, if the viewer role is set as the default and the OKR ownership-based roles are activated, only those actively involved in an OKR (they own and/or collaborate on the OKR) are granted additional permissions related to that OKR. Other users will only be able to view the OKRs.

![OKR ownership-based roles section of the OKR module's advanced permissions page.](/cms_trial/assets/d51972e3-e179-4fa7-abc5-214e39bfe845.png)

You can choose which roles to keep by toggling them on or off, and decide which permissions belong to each role. The **Permissions** section on this page lets you configure these settings.

## Customize permissions for individual roles

Check the permissions you want to assign to individual roles, including OKR ownership-based and custom roles. Changes in the **Permissions** section are saved automatically and applied instantly.

Permissions for the **Admin** and **Viewer** roles cannot be customized. You can only assign users and groups to them or set them to default roles.

![OKR advanced permissions. Some permissions are selected for individual roles.](/cms_trial/assets/a08db8b3-959f-4331-9725-d5fe2b04cf54.png)