# Manage external data access for Advanced Tables for Confluence

## External data access

Advanced Tables lets Confluence Site or Organization administrators control which external HTTPS domains the app can access to fetch CSV, JSON, Excel, and profile data.

This feature helps administrators manage external data access according to their organization's security policies while aligning with Atlassian's enhanced security requirements.

- You can approve up to 10 domains.
- Advanced Tables macros can fetch external data only from approved HTTPS domains, unless an administrator allows access to all external HTTPS domains.
- Users can use only HTTPS URLs for approved domains. For any other URL used, the macros show an error message.

You need Confluence Site or Organization administrator permissions to manage domains.

This page explains how to add, approve, and manage domains for external data access.

## Open the External data access page

To configure external domains, navigate to the **External data access** page:

1. Log in as a Confluence Site or Organization administrator and select **Settings** (▢).
2. In the left navigation, under **Apps**, click **Advanced Tables Configuration**.
3. The **Advanced Tables** **Configuration** page opens. Click **External data access**.
4. This page shows the list of approved domains and the domain entry field.

   Image — asset pipeline pending  
   AT\_External data access config.png

If no domains are approved and configured, the page displays a message.

Image — asset pipeline pending  
External data access\_No approved domains.png

**Limitations**

You can approve up to 10 specific domains. To add more domains when you've reached the limit, remove an existing domain first.

## View approved domains

The **Approved domains** table shows how many domains you've approved out of the maximum, for example, **3 of 10**. The table displays these columns:

- **Domain**: The approved domain, for example, `confluence.atlassian.com`.
- **Added by**: The name of the administrator who added the domain.
- **Date added**: The date the domain was added.
- **Actions**: Controls for managing the domain. Click the **Delete** (▢) icon to remove a domain.

Image — asset pipeline pending  
AT\_External data access.png

## Manage domains

You can add domains for external data access or allow all domains.

### Add a domain

To add a domain, on the *External data access* tab, provide the domain details.

- **Enter a domain**: Enter a domain name without specifying https:// or a path, for example, [*gitlab.com*](http://gitlab.com)
- The **Add domain** button is disabled until you enter a domain value. To add the domain, click **Add domain**.

  Image — asset pipeline pending  
  External data sources\_Add domain.png
- The *Domain* *Approval* dialog opens. Review the details and, click **Approve**.

  Image — asset pipeline pending  
  Domain approval dialog.png
- The domain is approved and added to the approved domains.

  Image — asset pipeline pending  
  External data access\_Domain approved.png

If you enter a domain that starts with http:// or includes a path, Advanced Tables displays an error message: “*Enter a secure HTTPS domain without a path”*.

Image — asset pipeline pending  
AT\_External data access\_domain error.png

### Allow all external HTTPS domains

- To let Advanced Tables macros fetch data from any external HTTPS domain, enter `*` in **Enter a domain** and click **Add domain**.

  Image — asset pipeline pending  
  AT\_allow all domains.png
- The *Domain* *Approval* dialog opens to review the change. To continue, click **Approve**.

  Image — asset pipeline pending  
  Approval dialog 2.png
- The `*` entry appears in the **Approved domains** table, indicating that Advanced Tables can access all external HTTPS domains.

Allowing all external HTTPS domains removes domain restrictions. Use this option only if your organization's security policy permits. Otherwise, approve specific domains.

- After you add `*`: The page displays a warning message, **Approved domains (all external domains)**, and a **Saved domains** section.

  - **Approved domains (all external domains)**: The table under **Approved domains (all external domains)** shows one row with domain entry : `*`, labeled **All external HTTPS domains**.
  - **Saved domains**: When you allow all external HTTPS domains, Advanced Tables moves previously approved domains to the **Saved domains** section. These domains remain saved but aren't used to control access.

    - To restore access restrictions to specific domains, remove `*`. In the **Approved domains** table, click the Delete icon in the `*` row.
    - The domains under **Saved domains** will move back to **Approved domains**.

      Image — asset pipeline pending  
      AT\_Approved and saved domains.png

### Add a domain while all external domains are allowed

If you have approved all external domains, then any new domain you add appears under the **Saved domains** section.

- For example, enter [google.com](http://google.com) and click **Add domain**.

  Image — asset pipeline pending  
  AT\_add domain to saved domains with all external added.png
- The domain [google.com](http://google.com) is saved under the **Saved domains** section.

  Image — asset pipeline pending  
  AT\_domain added to saved domain.png

### Remove a domain

You can remove a single domain or remove all at once.

1. In the **Approved domains** or **Saved domains** table, find the domain you want to remove. For example, [google.com](http://google.com).
2. In the **Actions** column, click **Delete** (▢).

   Image — asset pipeline pending  
   AT\_click remove to delete a domain.png
3. The domain [google.com](http://google.com) is removed from the **Saved domains** list. You will see a removal message.

After you remove a domain, Advanced Tables can no longer fetch data from it. Tables that use that domain stop loading data, and users will see an error message.

Image — asset pipeline pending  
AT\_domain removal message.png

If you remove \* from the **Approved domains (all external domains)**, the domains under **Saved domains** will move back to **Approved domains**.

### Remove all approved domains

- To remove all domains, including the Saved domains section, click **Remove all**.

  Image — asset pipeline pending  
  AT\_remove all domains.png
- This removes all domain entries, whether they are under **Approved domains** or **Saved domains**.

  Image — asset pipeline pending  
  AT\_All domains removed\_message.png
- Advanced Tables macros that import data from these domains can't load data until you approve the required domains again. The Confluence users will see an error message until the domains are approved.

## Troubleshooting

If a table doesn't load external data, check the following:

- If the domain is approved, verify that the source URL starts with `https://`.

  Image — asset pipeline pending  
  AT\_HTTP error.png
- Verify that the domain appears in the **Approved domains** section.

  - If you have not added any domain for external data access, then Confluence users will see a “*No approved domains*” message.

    Image — asset pipeline pending  
    AT\_No approved domains message in macros.png
  - If Confluence users use a domain URL that is not approved, they will see an error message.

    Image — asset pipeline pending  
    AT\_Error when domain is not approved.png
- Check whether the domain was removed after the macro was configured.

  - If you remove a domain that's used in a macro, the macro displays an error for the Confluence users.

    Image — asset pipeline pending  
    AT\_Table not available message on page\_users view.png
  - If you remove a domain that's used in a macro, as an administrator, you will see this error on the Confluence page.

    Image — asset pipeline pending  
    AT\_Table not available\_admin message.png
- Check whether the 10-domain limit has been reached. To add more domains, remove a domain you no longer need, then add the new one.

  Image — asset pipeline pending  
  AT\_ten domains error.png
- If you encounter a permission issue and cannot approve the domain, check whether you have the required Confluence Site or Organization administrator permissions.