# Configuration - Cloud

Watch this video for detailed configuration guidance, including how to set up and use custom Profiles.

## Advanced Tables Configuration

After installing or updating the Advanced Tables for Confluence app, configure the app settings in the Advanced Tables Configuration page.

You can navigate to the configuration page from either **Settings** or the **App connections** section.

To navigate to the configuration page from **Settings**:

1. Log in as a Confluence administrator and select **Settings**(▢).
2. In the left navigation, under **Apps**, click **Advanced Tables Configuration**.
3. The *Advanced Tables Configuration* page opens.

   ![Advanced Tables Global configuration page with app settings](/cms_trial/assets/a8a9b301-3ff0-4a3c-b9c1-d4616c36d662.png)

To navigate to the configuration page from the **App** **connections** section.

1. Log in to [Atlassian Administration](https://admin.atlassian.com/) as a Confluence administrator and select your **organization**.
2. In the left navigation pane, go to **Apps** and under **Sites**, click the **Site** name.
3. The **Site settings** page opens. Under **Site settings**, click **Connected apps**.
4. On the **Connected apps** page, search for **Advanced Tables for Confluence** and click **View app details**.

   ![Advanced Tables for Confluence in the Connected apps list](/cms_trial/assets/76bffa18-0287-4448-b97a-c470a4900844.jpg)
5. The app **Details** page opens. Go to the **Connections** tab.

   ![Advanced Tables app details page with the Connections tab](/cms_trial/assets/35c5b5b2-221b-45ad-877f-fc7ba0896eb4.png)
6. In the **App connections** section, for the Confluence app, under **Actions**, click **Configure**.

   ![Advanced Tables App connections section with the Configure option](/cms_trial/assets/22826e09-cfe3-4b83-a9f3-5307cf4f4daa.png)
7. The **Advanced Tables** **Configuration** page opens.

   ![Advanced Tables Global configuration page](/cms_trial/assets/3daf14b6-e80a-4717-b597-bb16cd95e9c6.png)

The following configuration options are available:

- [Global Configuration](/cms_trial/space/TBL/74812041/Configuration+-+Cloud/)
- [Profiles](/cms_trial/space/TBL/74812041/Configuration+-+Cloud/) (available for CSV Table, JSON Table, and Advanced Table Viewer macros)
- [Migration](#Migration)
- [External data access](#External-data-access)

### Global configuration

Use the *Global configuration* tab to manage app settings, including Rovo access and usage data collection.

![Advanced Tables Global configuration settings](/cms_trial/assets/3daf14b6-e80a-4717-b597-bb16cd95e9c6.png)

Click **Save** to save the modified settings.

As an administrator, you can enable or disable the global configuration settings:

| **Parameter** | **Default** | **Description** |
| --- | --- | --- |
| Enable Ask Rovo | ON | - This applies to the **Advanced Table Viewer** and **Native Table Enhancer** macros. - Enable this option toactivate the **Ask Rovo** button in the Advanced Table Viewer and Native Table Enhancer macros. When a user opens Ask Rovo in the macro, the table data is sent to Rovo for analysis. Before enabling, review [Rovo usage allowance](https://support.atlassian.com/rovo/docs/rovo-usage-limits/). - You can disable the **Enable Ask Rovo** toggle at any time to manage Rovo usage. When disabled, the Ask Rovo button remains visible in the macro but is disabled, with a tooltip prompting users to contact their Confluence Administrator. - For more information, refer to [Analyze Advanced Table Viewer data with Atlassian Rovo](/cms_trial/space/TBL/3429499007/Analyze+Advanced+Table+Viewer+data+with+Atlassian+Rovo/) and [Analyze Native Table Enhancer data with Atlassian Rovo](/cms_trial/space/TBL/3568173411/Analyze+Native+Table+Enhancer+%5BBeta%5D+macro+data+with+Atlassian+Rovo/).   - Rovo is automatically [activated](https://www.atlassian.com/software/rovo/guides/admin-guide/rovo-activation) for Enterprise, Premium, and Standard Cloud plans. To fully use Rovo, AI must be enabled on each site to which Rovo has been added. If Rovo is not enabled, contact your Atlassian Organization Administrator. [Read more](https://support.atlassian.com/organization-administration/docs/manage-rovo-access/). - If Ask Rovo isn't working, contact your Atlassian Organization Administrator to check **Atlassian Administration > Rovo > Rovo access** and confirm Confluence isn't on the blocked list. [Read more](https://support.atlassian.com/organization-administration/docs/manage-rovo-access/). |
| Help us improve the product | ON | Enable this option to report usage data that helps us continually improve the app. The app does not send any private user data or personally identifiable information. To learn more about what is being sent, refer to [Data security and privacy](/cms_trial/space/TBL/74815010/Data+security+and+privacy/). |

### Profiles

Use the *Profiles* tab to configure and manage reusable connection settings for accessing external data in supported macros.

Profiles consist of a common set of parameters that allow users to use the configured profile in the macros. Some advantages of using profiles are:

- Profiles allow user authentication required by some URLs to be hidden from page viewers and editors. Only Confluence administrators have access to this information.
- Enables macro editors to quickly configure the macro by reusing a shared definition for URL access.
- Relative addressing can be used, making the page content less likely to require changes when base URLs are relocated.

  - The macro-configured URL (that is not a full URL) is appended to the profile-provided URL.

As only the CSV Table, JSON Table, and Advanced Table Viewer macros have the ability to access external data through URLs, profiles can be used only in these macros.

The *Profiles* tab lists the available profiles and displays details such as **Profile name**, **Profile type**, and **URL**.

1. To add a profile, click **Add profile.**

   ![Advanced Tables Profiles tab with configured profiles](/cms_trial/assets/0efccc32-b572-4329-a57a-5e1d1a0f4020.png)

You can perform the following actions on this page:

- To edit the profile details, click **Edit** ([edit pencil icon]).
- To remove the profile, click **Delete** (▢ ).

1. Enter the profile details and click **Save**.

   ![Advanced Tables Add profile dialog with profile configuration fields](/cms_trial/assets/bd8cb203-a42d-41f6-92da-c8628f8fbe06.png)

| **Parameter** | **Description** |
| --- | --- |
| **Profile name** | Enter a name for the profile.  This name must be unique; otherwise, the details you specify overwrite the details of the existing profile. This can cause errors in pages where the profile is used. |
| **Profile type** | Specify whether this is a URL, GitLab, or GitHub profile. |
| **URL** | Enter the URL to access. If the *Profile type* is either *GitLab* or *GitHub*, the field displays a default URL that you can edit. |
| **User; Password** | - Enter the user name and password to access the specified URL. - For **Atlassian REST APIs**, ensure you enter the following details**:**    - **User**: Enter your email address.   - **Password**: Enter your **Atlassian API token**. Note that using your Confluence password will not retrieve data for profiles configured with Atlassian URLs. |
| **Access token** | *Applicable for GitLab and GitHub URLs*. Administrators must generate the access token in either the GitLab or GitHub application and enter it in the Access token field. |
| **URL parameters** | Enter any additional parameters to append to the URL. |
| **Request headers** | Displays the request header(s) generated as per the given information. |

To retrieve external data using a profile, ensure that the source HTTPS domain is approved in the [*External data access*](#External-data-access) tab; otherwise, the *Add profile* dialog displays a warning message.

### Migration

Use the *Migration* tab to migrate Advanced Tables legacy macros to new macros that receive ongoing updates and new features.

The Advanced Tables for Confluence app is deprecating the CSV, JSON Table, and Table Plus legacy macros.

The following table shows which macro replaces each legacy macro.

| **Legacy macro** | **New macro** |
| --- | --- |
| CSV | Advanced Table Viewer |
| JSON Table | Advanced Table Viewer |
| Table Plus | Native Table Enhancer |

As a Confluence administrator, you can:

- Scan a Confluence space for legacy macros.
- Review the migration impact and expected changes.
- Select legacy macros to migrate in bulk.
- Review and run the migration.
- Review migration results.
- Review migration history and retry failed migrations or failed macros.

![Advanced Tables Migration tab for migrating legacy macros](/cms_trial/assets/5a429fc2-e4c0-4a0f-8266-af5ff2682bb5.png)

You can migrate macros in one Confluence space at a time, and you can't roll back an entire bulk migration. For detailed migration steps and limitations, refer to [Migrate legacy table macros to new Advanced Tables macros](/cms_trial/space/TBL/3815178296/Migrate+legacy+table+macros+to+new+Advanced+Tables+macros/).

To reverse migration changes on an individual page, restore an earlier version of the page from its Confluence version history.

### External data access

Use the *External data access* tab to control which external HTTPS domains Advanced Tables can access to fetch CSV, JSON, Excel, and profile data. This helps you manage external data access to align with your organization's security policies.

As a Confluence Site or Organization administrator, you can:

- Add and approve up to 10 specific HTTPS domains.
- Allow access to all external HTTPS domains only if your organization's security policy permits. In this case, Advanced Tables moves any previously approved domains to the **Saved domains** section. These domains remain saved but aren't used to control access.
- View and manage approved domains.
- Remove individual domains or all domains at once.

![Advanced Tables External data access tab with approved and saved domains](/cms_trial/assets/ae625201-eda1-4549-abbc-0a4c0766adbb.png)

For detailed configuration steps, managing domains, and troubleshooting, refer to [Manage external data access for Advanced Tables for Confluence](/cms_trial/space/TBL/3842179130/Manage+external+data+access+for+Advanced+Tables+for+Confluence/).

Advanced Tables macros can't fetch external data from unapproved domains. If you remove an approved domain, macros that rely on it stop loading data unless you allow access to all external HTTPS domains.