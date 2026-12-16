# Why am I seeing a permission approval banner in Comala Document Management?

Comala Document Management updates automatically. New features, improvements, and bug fixes that don't require additional permissions become available without administrator action. However, when an update introduces new permissions, a Confluence site administrator must approve them before the app can use them.

The permission banner can appear in the following locations:

- **Global administration**
- **Space administration**
- **Workflow builder**
- **Document Activity**

![image-20261215-140318.png](/cms_trial/assets/fdec24b6-75b0-4c39-840a-ecefb5af8035.png)

The banner displays only the permissions that haven't yet been approved for your site and the features affected by them. The listed permissions and affected features may vary depending on your site's existing permissions.

If you don't have Confluence site administrator permissions, the banner asks you to contact your Confluence administrator to approve the new permissions.

![image-20261215-140354.png](/cms_trial/assets/236e5e24-3064-4417-b617-01ec8b97b1f7.png)

## How do I approve new permissions?

Only a Confluence site administrator can approve the new permissions.

To approve the permissions:

1. In Atlassian Administration, go to **Connected apps**.
2. Select **Comala Document Management**.
3. Click **Update** in the top-right corner.
4. Review the new permissions listed in the confirmation dialog.
5. Click **Update** in the dialog to approve the permissions.

After approval, Comala Document Management can use the new permissions, allowing the features that depend on them to work as expected.

For more information about updating an app in Atlassian Administration, see [Update an app](https://support.atlassian.com/organization-administration/docs/managing-an-installed-app/?utm_source=chatgpt.com#Update-an-app) in the Atlassian documentation.

## What happens if I don't approve the new permissions?

Without approval, Comala Document Management can't use the new permissions. As a result, features that depend on those permissions may be unavailable or have limited functionality.

## Can I dismiss the permission banner?

Yes. Select the **X** in the top-right corner of the banner to close it. The banner won't appear again for that user.