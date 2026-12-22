# Misc: User & Subscription Management

Add new users, change user roles, buy Timetracker after your trial ends, change your subscription, view invoices, and apply the Free plan.

## User Management settings

**User Management** resides under the *Settings* page of 7pace Timetracker or from *Azure DevOps Organization settings*/*(Extensions) 7pace Timetracker / Permissions*).

Image — asset pipeline pending  
Permissions.png

If you are a project collection administrator, you can assign any of your DevOps users the permissions and user roles they require. If you have a dedicated administrator of a system, that person is no longer required to have an administrator role (or a license) in 7pace Timetracker, but can still manage users.

### User roles general information

Keep in mind the following points when assigning permissions/user roles to your team members:

- Assignment of user roles determines the information and pages accessible to the user.
- All users who have access to 7pace Timetracker can create worklogs.
- Users have full control over their time tracking.
- If a worklog has been added by someone on behalf of a user (like a manager for a developer), both the manager and developer can alter that worklog the first time. However, if the developer makes any changes, it can be altered only by that developer going forward. Unless, a specific role has been selected in the "Editing Time" dropdown under **Settings** > **General** > **Rules**, allowing that role to edit other users' time.
- A user assigned the **NONE** role has no access to 7pace Timetracker. DevOps server (on-prem) users assigned to **NONE** can still see the *7pace Timetracker* tab, but can only see a *You don't have access to this feature.* message if selected. They can see the *7pace Timetracker* section on the work item form with the **Start Tracking** and **Add Time** buttons. Instead of the buttons being displayed, they will see a *You don't have access to this feature*. message. If they try to click any page in 7pace Timetracker, they will see a *This door is locked* message. DevOps services (cloud) users set to **None** cannot see the *Time* or the *7pace Timetracker* tab or any 7pace Timetracker pages at all.
- Changes made on DevOps server's own time management **Remaining Time** field are not restricted by 7pace Timetracker, even if these fields are set to be under the control of 7pace Timetracker.

### Licensed users - how to view and change user roles

Clicking the blue path link, as depicted in the above screenshot, brings you to the *Permissions* page, defaulting to show licensed users of 7pace Timetracker.

Image — asset pipeline pending  
Licensed\_User\_View\_Change\_Role.png

Selecting a user causes their current role to display (**Administrator**, in the example below) and a list of assignable roles to display on the right.

Image — asset pipeline pending  
Permissions\_Administrator.png

You can select multiple licensed users or click **Select all** and assign them to a new role all at once (helpful for larger teams).

When you select a user in the left panel and then click a corresponding **Role** in the right panel, the role that you assign to that user is immediately effective without having to save anything. The **None** role is an exception that asks for confirmation.

### Unlicensed users - adding new users

Image — asset pipeline pending  
Unlicensed\_User\_Add\_New.png

Clicking the blue **+ Add Users** button causes a separate window to open, displaying unlicensed users.

Image — asset pipeline pending  
Add\_Users\_Unlicensed.png

Select a user or multiple users, if applicable, and then click the **Assign Role** dropdown arrow on the right panel.

Image — asset pipeline pending  
Add\_Users\_Unlicensed\_Assign\_Role.png

To save your changes, click the blue **Add users** button at the bottom-right of the window. The window is closed and the unassigned user is now displayed in the licensed window.

## Accepting the 7pace Timetracker invitation email

When a new user is assigned a license for 7pace Timetracker for Azure DevOps, they receive an automated invitation email. Users must accept this invitation and agree to the policy to access the product features within Azure DevOps.

This step is easy to miss during onboarding. If a user has the correct Azure DevOps access level and a valid 7pace role but still cannot see or use 7pace, confirm that they received and accepted the invitation email.

## What you can do in 7pace

### How to add multiple users in ADO or Active Directory Groups

It is possible to add multiple users that belong to the same Active Directory group or Azure DevOps group.

1. On the **Organization Settings** > **Extensions** > **7pace Timetracker** > **Permissions** page, click the **Add Users** button.

2. Type the name of the user group. Once selected, you can see the list of all current users that belong to this group.

3. Select specific users or use the **Select all Unlicensed Users** option.

4. Assign roles to the selected users that belong to the group at that point in time.

Each license is assigned to an individual user and not to a group. As DevOps does not have webhooks on user group changes, it is not possible to dynamically un-assign licenses from users who are removed from the group or to assign new licenses to new members.

If you need to automate the process of license allocation within a certain group, we suggest using a Windows Scheduled Task that monitors the group’s user list, and then, assign or unassign roles with a POST function to call the [/api/rest/users/roles](https://timehub.7pace.com/api_reference/index.html?urls.primaryName=7pace%20Timetracker%20API%20documentation%20v3.2#/REST%20CRUD/Rest_users_roles_post:~:text=Timetracker%20licensed%20users-,Set%20roles%20/%20permissions%20for%20the%20list%20of%20Timetracker%20licensed%20users,-Parameters) endpoint of TimeTracker’s [REST CRUD API](https://appfire.atlassian.net/wiki/x/o4C3Sg).

### How to set the default role in 7pace Timetracker

As a project collection administrator, you can select the **Default** role that is automatically assigned to new users of 7pace Timetracker.

From the **Default Role** dropdown, select the role that best suits the desired permission level for your **Default** role.

Image — asset pipeline pending  
Set\_Default\_Role.png

Page refreshes and a *Role was successfully changed* message displays at the top of the page.

All users assigned to the **Default** role, now or in the future, instantaneously inherit these new permissions.

## Subscription Management settings

For a quick reference on plan tiers, pricing, and trial rules, see [7pace Timetracker Subscription Plans and Trial Information](/cms_trial/space/7TFA/3639738655/7pace+Timetracker+Subscription+Plans+and+Trial+Information/).

### Change your 7pace Timetracker subscription plan type

1. To change your current 7pace Timetracker subscription, navigate to *Settings* in **7pace Timetracker** > **Subscription** (users do not have access to the *Subscription* page of 7pace Timetracker). The plan selection page displays. Depending on the number of users selected in the **Users Assignable** dropdown, the plans applicable to the number of users displays. In the example, because you have less than 20 assignable users selected, the Ultimate plan is not available as a selection. Because you have more than three assignable users selected, the Free plan is also not available.

Image — asset pipeline pending  
Change\_Subscription\_Plan.png

1. Click the blue **Upgrade** button under **Team**. The order details page displays. Because you already had an existing Start annual plan, the difference in price between the two plans is computed and shown in the **Billed immediately** field. Because the Team plan is an upgrade from the Start plan, the cost of the original plan is deducted from what you are about to pay for your original plan. Likewise, if you decide to downgrade your plan, any overage remains as a credit on your account to be applied to your next invoice.
2. Click **Buy Now**. The *Activation Information* page displays the updated plan and relevant information.

### How to change from annual to monthly billing

1. To change your current 7pace Timetracker subscription from annual billing to monthly or vice versa, navigate to *Settings* in **7pace Timetracker** > **Subscription**.

1. Click the blue *Change* link under *Billing*. The *Your Order* page displays, defaulting to the opposite selection that you currently have. In the example above, the original subscription was an annual one, so when the order page displays, *Monthly* is the default.
2. Click **Change**. Under *Billing*, your subscription plan information now displays as **Monthly**.

### Add users on your 7pace Timetracker subscription

1. To change the number of users on your 7pace Timetracker subscription, navigate to *Settings* in **7pace Timetracker** > **Subscription**.
2. In the *Users* section, click **Change**.
3. In the *Users Assignable* section, use the up and down arrows to change the number of users to the new amount. The plan dollar amount changes to reflect the new number of users.

Image — asset pipeline pending  
Users\_Assignable.png

1. Click the blue **Continue** button on the applicable plan. The *Your Order* page displays, showing final dollar amounts.
2. Click **Buy Now** to finalize the change.

To decrease the number of users on your subscription to less than the number of users you currently have assigned to 7pace Timetracker, navigate to **Settings** > **User Management** (**Organization Settings** > **Extensions** > **7pace Timetracker** > **Permissions**). Change the user roles of the appropriate number of users to **None**.

Image — asset pipeline pending  
Choose\_Number\_of\_Users.png

### Change the billing address of your subscription

1. To change your 7pace Timetracker billing address, navigate to *Settings* in **7pace Timetracker** > **Subscription** (users do not have access to the *Subscription* page of 7pace Timetracker):

Image — asset pipeline pending  
Change\_Subscription\_Bill\_Address.png

2. At the top of the page, click *Billing*.

Image — asset pipeline pending  
Manage\_Billing\_Address\_Window.png

3. In the *Billing Address* section, click **Manage Billing Address**.

1. A popup window displays, allowing you to edit your billing address.

Image — asset pipeline pending  
Edit\_Bill\_Address.png

Make desired changes and then click the **Update** button.

### Change the payment details on your subscription

1. To change your 7pace Timetracker payment details, navigate to *Settings* in **7pace Timetracker** > **Subscription** (users do not have access to the *Subscription* page of 7pace Timetracker):

Image — asset pipeline pending  
Change\_Payment\_Details.png

2. At the top of the page, click *Billing*.

Image — asset pipeline pending  
Adjust\_Payment\_Details.png

3. In the *Payment Details* section, select **Adjust Payment Details**.

Image — asset pipeline pending  
Add\_Payment\_Details\_New.png

4. Type in your payment details in the required fields and click **Add**.

### Change the contact information on your subscription

1. To change your 7pace Timetracker contact information, navigate to *Settings* in **7pace Timetracker** > **Subscription** (users do not have access to the Subscription page of 7pace Timetracker):

Image — asset pipeline pending  
Change\_Contact\_Information.png

2. At the top of the page, click *Billing*.

Image — asset pipeline pending  
Manage\_Contact.png

3. In the *Contact Info* section, select **Manage Contact**.

Image — asset pipeline pending  
Update\_Contact\_Details.png

4. In the resulting popup window, make any necessary changes and click **Update**.

### How to find 7pace Timetracker invoices or credit notes

1. To view 7pace Timetracker invoices, navigate to *Settings* in **7pace Timetracker** > **Subscription** (users do not have access to the *Subscription* page of 7pace Timetracker):

Image — asset pipeline pending  
Find\_Invoices.png

2. Click *Invoices*.

Image — asset pipeline pending  
Invoices\_Tab.png

All invoices and credit notes display. You can click each invoice or credit note to download and/or print.

### How to Apply 7pace Timetracker's free subscription plan

To apply the Free plan (maximum of three users), if you are not currently on a trial of 7pace Timetracker, you must first cancel your current subscription. In addition, our Free plan is only available for 7pace Timetracker cloud, not the on-premise version. 7pace Timetracker Free is limited to three users and 500 visible worklogs per account with community support

1. To cancel your current 7pace Timetracker subscription to switch to the Free plan, navigate to *Settings* in **7pace Timetracker** > **Subscription** or from *Azure DevOps Organization settings*/*(Extensions) 7pace Timetracker*/*Permissions*). Please note that you must be a project collection administrator to have access to the *Subscription* page of 7pace Timetracker.

Image — asset pipeline pending  
Subscription\_Free.png

The *Activation Information* page displays. You can see that 13 users are currently assigned a license in the above example.

2. Click the blue *Cancel Subscription* link.

Image — asset pipeline pending  
Cancel\_Subscription\_Link.png

The cancel subscription confirmation popup window displays with **Cancel Immediately** (selected by default).

3. Click the **Confirm Cancellation** button.

Image — asset pipeline pending  
Confirm\_Cancellation.png

Page refreshes, and **Current Plan** displays as **Cancelled**.

4. Click the blue **Buy Now** button.

Image — asset pipeline pending  
Buy\_Now\_Button.png

The plan selection page displays, and because in this example there are more than three users assigned to 7pace Timetracker, the Free plan is grayed out and unavailable as a selection.

5. Close out the window and click *Permissions*.

Image — asset pipeline pending  
Permissions\_Tab.png

The organization users who are licensed and unlicensed to 7pace Timetracker are displayed.

6. Click a user's or multiple users' name(s).

Image — asset pipeline pending  
Permissions\_Administrator\_Users.png

The various user roles are displayed on the right side of the screen.

7. Select **None** as the user role for however number of users is required to bring the count down to three or less. A confirmation popup message displays.

8. Accept the user message so that only three users or fewer are licensed to use 7pace Timetracker.

9. Click **Subscription** again.

Image — asset pipeline pending  
Free\_Plan\_Available.png

The Free plan option now displays as available.

10. Click **Switch** to change to the Free plan. The Free plan is applied and active.