# Release notes Dec 15, 2026

**Release date**: December 15, 2026

This page outlines the updates included in the latest release of BigPicture.

**Version:** 8.77

---

## New

## Data Quality scanner ROLLING OUT

The [Data Quality](/cms_trial/space/SPM/4014211402/Data+quality+(Infobar)/) scanner helps you identify scheduling conflicts, dependency issues, and incomplete work item data directly in the Gantt module. It helps maintain accurate schedules, prevent delays, and improve delivery predictability.

![Data quality tab in the Gantt module.](/cms_trial/assets/b9c02fe1-a3de-46cb-82b9-f657c8fd8ea7.png)

## OKR report in the Reports module BigPicture Advanced

The new [OKR report](/cms_trial/space/SPM/3881566462/OKR+report/) available in the Reports module provides an overview of Objectives and Key Results (OKRs) within a selected box, helping you monitor progress and identify areas that need attention.

![Screenshot of the OKR report in the Reports module.](/cms_trial/assets/ba8b47cd-e21c-4d1f-ba29-4487b31855db.png)

Watch the video to learn more.

Video script

In this video, we'll explore the OKR report, one of the many reports available in BigPicture's Reports module.

The Reports module helps you turn project data into actionable insights, making it easier to monitor performance, identify potential issues, and make informed decisions.

With the OKR report, you can track progress across your Objectives and Key Results, see how they contribute to your strategic goals, and quickly identify areas that need attention.

Let's see how it works.

Once you’re in the Reports module, make sure that you’re in Edit mode.

For this example, we’ll create a new dashboard.

Click Create new chart and select OKR from the list.

This opens the OKR report configuration window, where you can customize which OKRs appear in your report.

You can filter OKRs by periods, labels, OKR types, owners, teams, and statuses. You can also specify date ranges for their expected start and end dates.

You can combine multiple filters to focus on the OKRs that matter most to you.

Once you've configured your report, click Save.

The OKR report is now available on your dashboard.

Let's take a closer look at the report.

At the top, donut charts provide a quick overview of the statuses of your Objectives and Key Results.

Each chart shows the number and percentage of OKRs in each status, helping you quickly assess overall progress and spot potential issues.

Below the charts, you'll find a detailed breakdown of your OKR hierarchy, including Strategic Themes, Objectives, and their associated OKRs.

For each Strategic Theme and Objective, you can see its name, description, progress percentage, and status.

This helps you understand how work is progressing across different levels of your OKR hierarchy.

The tables below provide more details about the associated OKRs, including their keys, names, statuses, progress, owners, and expected start and end dates.

This gives you both a high-level overview of your OKR performance and the details you need to identify areas that require attention.

You can also click an OKR key to open the corresponding OKR directly in the OKR module.

Remember that the report respects your OKR permissions, so you'll only see the Strategic Themes, Objectives, and Key Results you have access to.

That's all! The OKR report helps you stay on top of your objectives and make more informed decisions based on their progress.

Don't forget to like this video and subscribe to the Appfire YouTube channel for more tutorials and product updates.

See you in the next video!

## Include all children recurringly

Enable the[**Include all children recurringly**](/cms_trial/space/SPM/1918765868/Own-scope/) option to include all child work items at every level of the hierarchy in your box scope, even if they do not match the original scope criteria.

For example, if your selected Jira filter returns only epics, enabling this option also includes all their child work items, including nested sub-items.

![Screenshot of the Include all children recurringly option.](/cms_trial/assets/2b8413c7-d9fd-4df6-8127-dd4a382adf42.png)

## Time spent breakdown by contributor ROLLING OUT

You can now see how much time each person logged on a work item, regardless of who is assigned to it. This information is available in the Resources and Gantt modules.

## Enhancements

## OKR module BigPicture Advanced

### OKR module permissions

In-module permissions are now available under **Administration** > **Security** > **OKR module permissions**.

![Screenshot of the OKR in-module permissions tab.](/cms_trial/assets/204eb1ed-bf79-4683-8d5b-e71a99ed80de.png)

Access to the OKR module is based on:

- [App roles](/cms_trial/space/SPM/1918535770/App-level+permissions/) (**Administration** > **Security**)
- [In-module permissions](/cms_trial/space/SPM/1918765815/OKR+module+permissions/) (**Administration** > **Security** > **OKR module permissions**)

To learn more, see the video.

Video script

In this video, we'll explore how permissions work in the BigPicture OKR module and how you can control who can access, manage, and edit OKRs.

By configuring permissions, you can give your teams the access they need while keeping important settings under control.

First, there are two roles that determine access to the OKR module.

- The App OKR Admin role provides full access to the module, including managing settings and OKRs.

- The App OKR User role allows access to the module, but the available actions depend on in-module permissions.

Without either of these roles, you can't access the OKR module.

Now, let's explore in-module permissions, which you can find under the OKR module permissions tab. Remember that the App OKR Admin role overrides all in-module permissions, granting full module access except for Restricted OKRs.

Here, you can choose from five permission options, depending on how you want to manage access to OKRs and module settings.

- The first option is Full Access, which is selected by default. With this option, everyone with access to the OKR module can view, create, and edit OKRs, as well as change company settings.

- The next option is Global settings control. Everyone can still view, create, and edit OKRs, but only selected people can change OKR settings. This is useful when you want to restrict module configuration without limiting everyday OKR management.

- Next, we have Editing control. With this option, everyone can view OKRs and change the settings, but only selected people can create or edit OKRs. This helps you control who can manage OKR content while keeping the settings accessible.

- If you need more flexibility, select Global settings & editing control. This option combines the previous two settings, letting you manage editing and settings permissions separately. People without either permission can only view OKRs.

- Finally, let's explore Advanced setup, which gives you more detailed control over permissions.

Here, you can assign global roles to specific people or teams. By default, there are two roles: Admin and Viewer, but you can also create custom roles to match your organization's needs.

You can also choose which role is assigned to new people by default.

Another option is to enable OKR ownership-based roles. These provide additional permissions based on whether someone is an OKR Owner, Collaborator, or Team member.

Below, you'll find a permissions table where you can configure exactly what each role can do.

For example, you can decide who can create, edit, or delete OKRs, view progress dashboards, or manage module settings.

This setup is particularly useful when different teams need different levels of access.

That's all! You now know how to manage permissions in the BigPicture OKR module and control who can view, edit, and configure OKRs.

Don't forget to like this video and subscribe to the Appfire YouTube channel for more tutorials and product updates.

See you in the next video!

### Improved OKR selection when linking to boxes

When using the [**Link to box**](/cms_trial/space/SPM/1918834116/Link+OKR+to+box/) button, you can select individual parent OKRs from the context menu or select a parent OKR and all of its child OKRs.

![The Manage connected OKRs modal with a list of available OKRs.](/cms_trial/assets/752fc98d-08b5-4485-bd2c-9b9be9d1c309.png)

### OKR activity tracking

The [**Activity**](/cms_trial/space/SPM/1918536390/OKR+details+page/) section provides a chronological history of changes to your OKRs, including manual and automated status and progress updates. It also tracks changes to OKR fields, linked boxes, and linked work items, as well as posted progress updates.

![Screenshot of the Activity section in the OKR module.](/cms_trial/assets/d034bf3e-4f44-469c-a415-d8436a2077d8.png)

## Jira Teams integration restored

The [Create teams based on Jira teams](/cms_trial/space/SPM/1918801541/Create+teams+based+on+Jira+teams/) functionality is available again. You can now create BigPicture teams based on your existing Jira teams.

## Workload contouring

The [workload contouring](/cms_trial/space/SPM/1918767273/Workload+contouring/) aggregation matches the Resource’s module timeline aggregation (daily, weekly, monthly, etc.).

![Screenshot of the Workload contouring aggregation.](/cms_trial/assets/3be1997e-912a-4d03-8211-e08ef5b5ba75.png)

---

**Questions and feedback**

- Explore exciting features, pricing updates, reviews, and more on the Marketplace. [unmapped inline: placeholder]
- Stuck with something? Raise a ticket with our [support team](https://appfire.atlassian.net/servicedesk/customer/portal/11).
- Do you love using our app? Let us know what you think [here](https://marketplace.atlassian.com/apps/1215158/bigpicture-enterprise?tab=overview&hosting=cloud).

**Credits**

A heartfelt thank you to our valued customers! Your incredible support and feedback inspire us to continually improve our apps and products. You are the driving force behind why we create software. We appreciate your trust in BigPicture Enterprise Cloud!

|  |  |
| --- | --- |
| **Release date** | December 15, 2026 |
| **Highlights** | - NEW    - Data Quality scanner   - OKR report in the Reports module   - Include all children recurringly   - Time spent breakdown by contributor - ENHANCEMENTS    - OKR module permissions   - Improved OKR selection when linking to boxes   - OKR activity tracking   - Jira Teams integration restored   - Workload contouring aggregation matches the Resource’s module timeline aggregation |