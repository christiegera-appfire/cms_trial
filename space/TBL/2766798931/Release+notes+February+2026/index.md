# Release notes February 2026

**Release date**: February 2, 2026

Our team is thrilled to announce the latest release of Advanced Tables for Confluence.

Version: 3.0.0

---

## Enhancements

## Migration to Forge Remote

The Advanced Tables for Confluence app has moved to [Forge Remote](https://developer.atlassian.com/platform/forge/remote/).

**Connect End of Support**:

- Atlassian has [announced](https://www.atlassian.com/blog/developer/announcing-connect-end-of-support-timeline-and-next-steps) the end of support for the Connect framework in late 2026.
- Appfire recommends upgrading the Advanced Tables for Confluence app to the Forge Remote version to stay current with future enhancements and security updates.

### Upgrade to Forge Remote

To upgrade the app to the Forge Remote version, you need administrative privileges.

1. Log in to <https://admin.atlassian.com/> and select your **organization**.
2. In the left navigation pane, go to **Apps** and under **Sites**, click the **Site** name.  
   The *Site settings* page opens.
3. Under **Site settings**, click **Connected apps**.
4. From the **Connected apps** page, you can view, update, configure, and uninstall installed apps.
5. The Advanced Tables for Confluence app displays an **Update** label. Click **View app details**.

   Image — asset pipeline pending  
   Advanced Tables connected app details page for Advanced Tables for Confluence
6. To upgrade the app, click **Update**.

   Image — asset pipeline pending  
   Advanced Tables app update screen in Confluence administration
7. The *Confirm app update* dialog opens. Click **Update**.

   Image — asset pipeline pending  
   Advanced Tables confirm app update dialog

- **Do not access the app** in the cloud **until the upgrade is complete and a few minutes have passed** to allow the cloud processing to finish.
- Take a look at the Atlassian article [Data recovery for apps with hosted storage](https://developer.atlassian.com/platform/forge/runtime-reference/storage-api/#data-recovery-for-apps-with-hosted-storage). If you have any questions, contact our [support team](https://appf.re/support).
- After the upgrade, if any Advanced Tables macros are not displaying content on your Confluence page, try editing the macro and saving the configuration to refresh it.

- Until you upgrade the app, you will continue using the existing **Connect on Forge** version.
- Both **Connect on Forge** and **Forge Remote** versions support the same features and functionality.

---

## Improved the Advanced Tables macro editor experience

After migration to Forge remote, the Advanced Tables for Confluence macros include minor enhancements to the editor experience, improving usability while preserving existing configurations.

### Table Plus macro

- The **Table Plus macro** editor now opens in a dialog box, providing a more streamlined experience.
- The macro parameter configuration remains unchanged.

Image — asset pipeline pending  
Advanced Tables Table Plus macro configuration in Forge editor

Previously, the Table Plus macro legacy editor appeared as a right-hand panel on the Confluence page.

Image — asset pipeline pending  
Advanced Tables Table Plus macro configuration in legacy editor

---

### CSV (Comma Separated Values) macro

The **CSV macro** editor opens in a dialog, just like the legacy editor, with minor CSS improvements.

Image — asset pipeline pending  
Advanced Tables CSV macro editor in Forge remote

CSV macro legacy editor

Image — asset pipeline pending  
Advanced Tables CSV macro configuration in legacy editor

---

### JSON macro

The **JSON macro** editor opens in a dialog, just like the legacy editor, with minor CSS improvements.

Image — asset pipeline pending  
Advanced Tables JSON macro editor in Forge remote

JSON macro legacy editor

Image — asset pipeline pending  
Advanced Tables JSON macro configuration in legacy editor

---

### Attachment Table macro

- The **Attachment Table macro** editor now opens in a dialog box, providing a more streamlined experience.
- The macro parameter configuration remains unchanged.

Image — asset pipeline pending  
Advanced Tables Attachment Table macro configuration in Forge editor

Attachment Table macro legacy editor

Image — asset pipeline pending  
Advanced Tables Attachment Table macro configuration in legacy editor

---

### Advanced Table Viewer macro

- The Advanced Table Viewer macro editor now opens as a full-screen overlay on the Confluence page; previously, it opened as a full-screen dialog.
- You can still switch to Full-screen view from the Confluence page **view** mode; previously, it was available in both **view** and **edit** mode.

Image — asset pipeline pending  
Advanced Tables Advanced Table Viewer in old editor

Previously, the editor opened a full-screen dialog.

Image — asset pipeline pending  
Advanced Tables Advanced Table Viewer macro in old editor

---

**Questions and feedback**

- Explore exciting features, pricing updates, reviews, and more on the [Marketplace](https://marketplace.atlassian.com/apps/197/advanced-tables-for-confluence?hosting=cloud&tab=overview).
- Stuck with something? Raise a ticket through our [support portal](https://appf.re/support).
- Do you love using our app? Let us know what you think [here](https://marketplace.atlassian.com/apps/197/advanced-tables-for-confluence?hosting=cloud&tab=reviews).

**Credits**

Thank you to our valued customers! Your incredible support and feedback inspire us to improve continuously. We appreciate your trust in Advanced Tables for Confluence!

---