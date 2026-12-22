# Manage access to the Jira Service Management Customer Portal

## Overview

When you provide premium support through Jira Service Management (JSM), your customers need access to reports so they can check things like whether SLAs are being met or breached. Without a way to share those reports directly, teams fall back on manual workarounds: exporting JSM reports to documents, creating PDFs, and sending them by email.

Dashboard Hub lets your administrator share specific reporting dashboards through your JSM portal with customers, organizations, and Jira users, groups, and projects.

## Global Settings

Go to **Dashboard Hub** > **App Settings** > **Global Access Restrictions**. Turn on **Restrict Access to the Customer Portal**.

Image — asset pipeline pending  
The Restrict Access to the Customer Portal option turned on in Global Settings

Admins can then add customers and organizations to view dashboards through the JSM Customer Portal. Customer portal users can’t be granted Edit permissions. In the next section, we’ll explain how to grant access to dashboards JSM Customer Portal users.

### Work Item link policy

You can control how links behave in the dashboards shared through the JSM Customer Portal:

- **Redirected to the issues in Jira:** When a user clicks a link or chart section, the user is redirected to the list of issues in Jira.

Only users with access to the Jira instance will be able to see this list. If the user doesn’t have the right permissions in Jira, the list won’t be displayed.

- **Users are redirected to the list of requests in their service desk:** When a user clicks a link or chart section, they are redirected to the list of requests they have raised in the Customer Portal.
- **Not presented with the option to click through issue keys, charts, and graphs**: Users cannot click links or chart sections.

## Permissions for the Customer Portal

Customers and organizations can be granted access to view dashboards in the Customer Portal section of the dashboard settings.

To open Dashboard Settings from a dashboard, select **More actions** (**…**) > **Dashboard settings**.

You can create a single dashboard for all your organizations (for example, to showcase your public roadmap or work in progress) and use **Allow any organization**.

Image — asset pipeline pending  
The Allow any organization option selected in the Customer Portal panel in dashboard settings.

Jira users won’t appear here, just users of your Customer Portal and organizations. Select the ones you’d like to provide access to.

Image — asset pipeline pending  
The dashboard settings dialog lists groups, organizations, projects, and users with access, including Iris Foster as a user.

## Content filtering of shared dashboards

Enable content filtering to limit the dashboard's content to the viewer's specific organization.

Image — asset pipeline pending  
DH-enable content filtering.png

Even if the viewer has access to this dashboard, the content displayed will be limited to issues/tickets belonging to their organization.

**Security enhancement**: Issues/tickets without an organization won’t be available when filtering content. If an issue has an empty organization field, it won’t be shown.

### Available gadgets

This filterapplies only to data from the local Jira instance (all Jira Service Management gadgets, but also the JQL Custom Charts, Formula Cards, Cycle Time, and Lead Time gadgets); data from other gadgets or external instances won’t be displayed.

If the user sees a gadget with the following message:

> You cannot view the content of this gadget. The person sharing the dashboard has activated the “Content filtering” functionality.  
> Contact the person sharing this dashboard for further information.

It means that the content has been filtered.

## Customer Portal

When the customer accesses to the portal, a new **Dashboard Hub** option appears in the menu.

Image — asset pipeline pending  
The Dashboard Hub option in the user menu of a customer portal.

This option redirects the customer to a window with all the dashboards to which this customer has been granted access.

Image — asset pipeline pending  
Example dashboards available to a customer in the customer portal.

## See also

- [Feature Management](/cms_trial/space/RDD/2141683713/Feature+Management/)
- [Datasource Restrictions](/cms_trial/space/RDD/1900118024/Datasource+Restrictions/)
- [Dashboard permissions](/cms_trial/space/RDD/146309693/Dashboard+permissions/)
- [Global Access Restrictions](/cms_trial/space/RDD/146309685/Global+Access+Restrictions/)