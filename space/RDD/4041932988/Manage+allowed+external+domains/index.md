# Manage allowed external domains

Use the *Allowed external domains* tab in Dashboard Hub's *Global Settings* to control which websites the External Page gadget can display.

Dashboard Hub uses Atlassian's customer-managed egress functionality to give administrators control over which external domains the app can access. You can approve up to 10 domain entries.

Only approved domains can be embedded in dashboards.

## Before you begin

You must have administrator access to configure allowed external domains.

Consider the following when adding a domain:

- Approve only domains you trust and that your organization uses.
- Websites that use `X-Frame-Options` or `frame-ancestors` security restrictions to prevent embedding can't be displayed, even if you approve the domain.
- If a website redirects to another domain, you must also approve the destination domain.
- Websites that rely on third-party cookies for authentication might not display or authenticate as expected.

![The Allowed external domains page in Dashboard Hub's Global Settings](/cms_trial/assets/ab20a8d8-2d67-40de-9f75-b39e6f3596c9.png)

## How to add a domain

1. In the Jira or Confluence sidebar, select **Apps**.
2. Locate Dashboard Hub and click **More actions** (⋯).
3. Select **App Settings**.
4. On the *Global Settings* page, select the *Allowed external domains* tab.
5. Enter the domain you want to allow, for example, `docs.example.com`.
6. Click **Add domain**.

   ![The approval confirmation window for Allowed external domains in Dashboard Hub](/cms_trial/assets/f9771692-d844-4778-939b-225d9256ba2d.png)
7. Complete the approval process required by Atlassian.

Once approved, you can use the domain in the External Page gadget.

The *Allowed external domains* tab displays how many of the 10 available domain entries you've used.