# AI Copilot and Insights

## Overview

Use Copilot to build a dashboard from a single description, add and configure gadgets, and understand what your dashboard shows with AI Insights, all in plain language. Copilot works with Jira, Jira Service Management and Confluence gadgets in Dashboard Hub for Jira and Dashboard Hub for Confluence.

With Copilot, you can:

| **What you can do** | **How it helps** |
| --- | --- |
| Build a dashboard | Get a complete first version of a dashboard from one description, instead of adding gadgets one by one. |
| Add a gadget | You don't need to know which gadget to choose or how to set it up. Describe what you want to see, as broadly or as precisely as you like. |
| Edit a gadget | Change what a gadget shows without going through its settings or writing JQL. |
| Get insights | See what stands out on your dashboard and what to do next, without reading every chart. |

**Results can vary.** Copilot and Insights use AI, so the same request can give different results each time. Nothing changes until you save a suggestion or act on it, so always review suggested gadgets, configurations and recommendations first.

## Before you begin

You can use Copilot if you have Dashboard Hub Pro or Dashboard Hub for Confluence on Atlassian Cloud. You also need:

- **AI features turned on**: The **Enable AI features for this site** toggle is on by default for sites with an active trial or commercial license. A Jira administrator can change it in *Global Settings*.
- **US data residency**: Your Dashboard Hub data must be hosted in the US region. See [Data residency](/cms_trial/space/RDD/146309741/Data+Residency+(Cloud)/).

### Who can use Copilot

Copilot doesn't give you any extra access. If you can't do something manually, you can't do it with Copilot either. The options in Copilot depend on your dashboard permissions:

| **If you can** | **You can** |
| --- | --- |
| Only view the dashboard | Get insights |
| Edit the dashboard | Configure gadgets and get insights |
| Create a dashboard | Build a dashboard, configure gadgets, and get insights |

## Open Copilot

Open a dashboard in Dashboard Hub, then click **Copilot** at the bottom-right of the page. The Copilot panel opens. You can drag it to move it, resize it, or select **Copilot** again to minimize it.

![DH-copilot button.png](/cms_trial/assets/5f552f08-5035-4bec-8e1d-1eaa9a9fed65.png)

What you can do next depends on the dashboard:

- **On a new blank dashboard**: You can configure a new dashboard, or add a gadget.
- **On an existing dashboard**: You can configure a new gadget or get insights.

![DH-copilot-blank.png](/cms_trial/assets/0613e484-4cad-41f2-8722-e1b6592137d0.png)

## Build a new dashboard

Use this when you want Copilot to build a whole dashboard for you. Give the dashboard a name at the start, or after you save the AI-configured dashboard.

1. Select **Actions** (•••) > **Create dashboard** to open a blank dashboard.
2. Click **Copilot** at the bottom-right of the dashboard, then select **Configure a new dashboard**.
3. Describe what you want the dashboard to show. Include everything you want it to cover, because Copilot builds the dashboard from this one description. Copilot might ask more details such as project names, dates, or chart types.

   ![DH-Copilot-building dashboard.png](/cms_trial/assets/f8a3190d-65b3-4918-8f70-a0c312f32e11.png)
4. Copilot adds gadgets to your dashboard. Review each configuration summary. To change one, click **Refine** in Copilot.

   ![DH-copilot-complete.png](/cms_trial/assets/6a5691f3-1ce0-4670-a977-8d2b80998dd4.png)
5. Click **Save** to keep the dashboard.

After Copilot build the dashboard, you can't ask it to change the whole dashboard. Instead, change gadgets one at a time, or add more gadgets with Copilot or with **Add gadget** at the top of the dashboard.

## Add a gadget with Copilot

Use this on an existing dashboard to work on one gadget at a time.

1. Click **Copilot** at the bottom-right of the dashboard, then select **Configure a gadget**.
2. Describe what you want the gadget to show, for example: *"Show me the status of my current sprint."* Copilot opens the dashboad edit mode and adds a gadget.
3. If Copilot asks for more details, give them in the Configuration Assistant. See *Configure a gadget with the Configuration Assistant*.
4. When you are happy with the settings, click **Save dashboard**.

Copilot resolves one gadget per chat. Once it adds a gadget you need to conclude the chat before you add another. If you don’t want to use a gadget, or proceed with the request, click the **Back** (<) button at the top of the panel.

## Configure a gadget with the Configuration Assistant

You can also get help in the configuration page of Jira, JSM, and Confluence gadgets. Copilot works from the dashboard. The Configuration Assistant works inside a gadget’s configuration page, so you can get AI help while you set up or change one gadget yourself. It’s available for Jira, JSM and Confluence gadgets.

![DH-Assistant in config.png](/cms_trial/assets/477a9e09-83a6-496c-a39b-64e65814613d.png)

**To get help with gadget configuration:**

1. Open a dashboard, then click **Edit** in the top-right of the page.
2. Open the gadget configuration:

   - **New gadget:** Select **Add gadget**, find the gadget, then select **Add**.
   - **Existing gadget:** On the gadget, select **Actions** (•••) > **Configure**.
3. Click **Assistant** in the bottom-right of the page. The Configuration Assistant opens.
4. Type what you want the gadget to show, or ask a question about its settings.
5. Review the settings.
6. When you are happy, close the assistant then save the gadget.

### Tips for better results

These tips apply when you generate a dashboard or configure a gadget:

- Say what you want to see, and for which space, board or team.
- Include a time frame or sprint if it matters. For example, *"this sprint"* or *"the last 30 days"*.
- If the result isn't right, try a more specific description.

## Get insights with AI Insights

Anyone who can view a dashboard can use AI Insights. It reads the live data in your gadgets and summarizes it in plain language: trends, what stands out, and what needs a closer look. Insights are short and structured so you can scan them quickly.

To get insights, select **Copilot**, then select **Get insights**.

Insights cover all compatible gadgets on the dashboard. On dashboards with multiple slides, they cover the active slide only.

![DH-AI-insights-insights.png](/cms_trial/assets/639f074a-be15-4d11-ae25-307a48812aea.png)

### Read insights

Expand an insight to read it. For example:

- Open issues rose 18% this week, mostly in the Payments project.
- 3 of the 5 teams on this dashboard are behind their sprint target.
- Bugs marked Highest priority have been open for 12 days on average, up from 7 last month.
- 6 OKRs haven’t been started.

### Review recommendations

Recommendations suggest next steps. Nothing changes unless you act on them. For example:

- New bugs are coming in faster than they're being fixed. Consider setting aside time each sprint for bug fixing.
- One person is assigned almost half of the open issues. Consider sharing the work more evenly across the team.
- With this many categories, the differences are hard to see. Try a different chart type or fewer categories.

![DH-AI-insights-recommendations1.png](/cms_trial/assets/8067d6e3-1c73-41eb-b592-594bcad8adb5.png)

Some recommendations include a filter, for example to narrow a date range or the work items shown. Select the filter link to apply it to your dashboard. The filter only changes your current view, not the underlying data.

### Ask follow-up questions

Ask follow-up questions in the chat, including how-tos. Answers use the context of your dashboard, so you don't need to explain it. For example:

- *"What's the biggest risk to this sprint?"*
- *"Why did our velocity drop?"*
- *"How do I add more segments?"*

### Include insights in subscription emails

To add an insights summary to a dashboard subscription email, turn on **Include AI insights** on the *Create subscription* or *Manage subscription* page. An administrator must first turn on **Allow AI insights in subscription emails** in *Global Settings*.

## AI usage limits

Copilot has monthly usage limits. These apply to all the AI features: Copilot, Insights, and Configuration Assistant. Each time you get insights, configure a gadget, or ask a follow-up question, it counts towards your usage. There are two limits:

- **Your personal limit**: How much you can use AI each month.
- **Your site's limit**: How much everyone on your site can use AI each month, combined.

If you reach either limit, AI features stop until the limit resets on the 1st of the month.

### Processing limits

If a dashboard shows a lot of data, AI processing might not be available. If this happens, update your gadget configurations to reduce the data.

## Troubleshooting

| Issue | What to do |
| --- | --- |
| **Copilot** doesn't appear | AI features might be turned off for your site, or your Dashboard Hub data might not be hosted in the US region. Ask your Jira administrator to check the **Enable AI features for this site** toggle in *Global Settings*. |
| You only see **Get insights** in Copilot | You can only view this dashboard. To add or edit gadgets, ask the dashboard owner for edit access. |
| Insights aren't available for your dashboard | Your dashboard might show too much data for AI processing. Update your gadget configurations to reduce the data. |
| You've reached your AI usage limit | Your personal limit or your site's limit has been reached. Limits reset on the 1st of the month. See *AI usage limits*. |