# Global administration

## Global configuration

Global administration is available to Confluence site administrators.

Navigate to **Apps** > **Comala Document Management** to access the global settings.

Global settings are organized into five tabs:

- **Get Started**: Explore the app, discover popular use cases, and find support resources.
- **Global Document Report**: View documents across spaces and filter by space, workflow, state, assigned reviewers, or pending reviewers. Export the report to CSV.

- **Global Workflows**: Create, manage, and version-control workflows that can be linked or copied across multiple spaces. See [Global workflows](/cms_trial/space/CDMC/2276786309/Global+workflows/) for more details.
- **Global Settings**: Configure content restriction controls and other global preferences.
- **OTP Administration** (**E-Signatures)**: Manage signing tokens for all reviewers in the instance. See [E-signatures](/cms_trial/space/CDMC/2192903044/E-signatures+(credentials)/) for details.

![image-20261023-055355.png](/cms_trial/assets/fdf81029-4ba1-49e6-ada2-e61a98414b23.png)

Comala Document Management updates automatically. However, when an update introduces new app permissions, a Confluence site administrator must approve them before the app can use them. Until approval, features that depend on these permissions may be unavailable or have limited functionality.

For instructions on approving new permissions, see [Why am I seeing a permission approval banner in Comala Document Management?](/cms_trial/space/CDMC/4022567094/Why+am+I+seeing+a+permission+approval+banner+in+Comala+Document+Management%3F/).

## OTP Administration: Users with signing tokens

If [E-signature](/cms_trial/space/CDMC/2192903044/E-signatures+(credentials)/) (OTP Administration) is enabled for an approval, reviewers must set up a signing token using an authenticator app. Administrators can manage all signing tokens from the *OTP Administration* tab.

In global administration, to access the **Users with signing tokens** screen:

- Navigate to **Apps** > **Comala Document Management** to access the global settings.
- Go to the *OTP Administration* tab. You’ll find the list of users with approval signing tokens.

The screen displays the following:

- User name
- Token expiry date
- Date created
- Last token usage attempt by each user
- Number of failed token authentication attempts by each user

![image-20261023-111439.png](/cms_trial/assets/396eb6ef-9964-457d-8e8b-2d4671909088.png)

As a global administrator, you can also set an expiry date for a user token or remove the token.

- **Set expiry date**: To amend a token's expiration date. Click the **X** icon to clear the existing expiration value. However, *the token expiration date* *can't be blank*.

  ![image-20261023-111745.png](/cms_trial/assets/e93fdd81-7e1d-4a3a-b29b-5642e5b6e6ab.png)
- **Remove token:** To remove the user’s approval signing token from the site. When a user’s signing token is removed, they must set up a new token using a third-party authentication app.

![image-20261023-111901.png](/cms_trial/assets/2501c82f-dbd1-4e2e-be59-5378408d55d6.png)

### Content restriction settings

**Configure how CDM handles restricted pages** from the *Content Restrictions* section under *Global* *Settings*. Two toggles are available:

- **Grant Automatic Add-on User Access**: Automatically grants the add-on edit access when users restrict a document. Turn this off to prevent the add-on from accessing restricted pages (workflows stop functioning on those pages).
- **Enforce & Lock Space-Level Override**: Enforces the above setting globally and locks it for space admins, preventing them from overriding it at the space level.

![image-20261023-112007.png](/cms_trial/assets/c4fe0a88-a366-431e-abde-32e1b5e04961.png)

Settings visibility is based on user permissions. Each tab in *Space Settings* and *Global Settings* is shown or hidden depending on the user’s role:

- **Non-admin users** see only the *Document Report* tab in *Space Settings*.
- **Space admins** can access the *Space Workflows* and *Settings* tabs.
- **Site admins** can access *Global Settings*.

## Global permissions configuration

Installing the app also automatically adds Comala Approvals for the Confluence Cloud app system user and [configures global and space permissions for the app system user](/cms_trial/space/CDMC/2192870224/App+scope+and+permissions/).

## App access for a Confluence site accessed behind a company firewall

Some users access Confluence behind a corporate firewall that limits the URLs they can access.

Recent updates to the app use asynchronous notifications of state changes that require one or more URLs.

If the app is used behind a firewall, it may not behave as expected, as the app functions require access to these URLs.

The following URLs need to be on the **URL Allow List** or equivalent for your company firewall for the app to function correctly

- `https://doc-m.comalatech.app`
- `api.sparkpost.com`
- `https://publishing.comalatech.app`
- `api2.amplitude.com`

### Related topics

- [Global workflows](/cms_trial/space/CDMC/2276786309/Global+workflows/)
- [E-signatures](/cms_trial/space/CDMC/2192903044/E-signatures+(credentials)/)
- [Space administration](/cms_trial/space/CDMC/2192776249/Space+administration/)
- [Workflow state dialog](/cms_trial/space/CDMC/2193129918/Workflow+state+dialog/)