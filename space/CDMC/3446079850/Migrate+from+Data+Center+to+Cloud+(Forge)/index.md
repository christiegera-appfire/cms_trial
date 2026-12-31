# Migrate from Data Center to Cloud (Forge)

Migrate Comala Document Management (CDM) from Confluence Data Center to Confluence Cloud using the Atlassian Confluence Cloud Migration Assistant (CCMA).

---

## About this guide

As part of Atlassian's platform modernization, Comala Document Management for Cloud has been rebuilt on the Atlassian Forge platform. Starting July 1, 2026, all new Data Center to Cloud migrations use this updated architecture.

This rebuild brings several improvements to the migration experience:

- **No page-restriction removal required**: restricted pages are handled automatically during migration.
- **Faster migrations**: backend optimizations deliver significant performance improvements for bulk data transfers.
- **Migration Dashboard**: monitor batch progress in real time and retry only failed batches without restarting the entire migration.
- **Resilient retries**: successfully migrated data is retained if a batch fails.
- **Automatic metadata migration**: document metadata and page parameters are included in the migration without a manual export step.

Before you begin, ensure your Data Center instance is running a supported version of Comala Document Management for Data Center. The minimum version depends on your Confluence Data Center version. See [Version requirements](https://appfire.atlassian.net/wiki/spaces/CDMCCD/pages/3406004237/Migrate+from+Data+Center+to+Cloud+Forge#Version-requirements) below.

If you started your migration testing before July 2026 and are following a previously agreed migration plan with Appfire Support, refer to this [migration guide](/cms_trial/space/CDMC/2192967667/Migrate+to+Confluence+Cloud/).

---

## Version requirements

|  |  |  |
| --- | --- | --- |
| **Confluence DC version** | **Minimum CDM DC version** | **CDM Cloud version** |
| 8.5.10 – 9.5.4 | **v9.0.1+** | **v41+** (Forge) |
| 10.x | **v10.0.0+** | **v41+** (Forge) |

Install the latest version of Confluence Cloud Migration Assistant (CCMA).

Use the minimum CDM Data Center version that matches your Confluence Data Center version. Migration tests performed with earlier versions are not valid with the current Cloud version.

---

## What gets migrated

| **Component** | **Included in migration** | **Details** |
| --- | --- | --- |
| Global workflows | ✅ | Translated to cloud-compatible equivalents. |
| Space workflows | ✅ | Label conditions and invert labels are preserved. |
| Workflow triggers | ✅ | Additional trigger events are supported, including label-added, label-removed, approval, rejection, and content update events. |
| Workflow trigger conditions | ✅ | Additional label conditions and multiple-value comparisons are supported. |
| Approval settings | ✅ | Additional reviewer and assigner settings, including eligible and excluded users and groups, are migrated. |
| Value references | ✅ | Supported Data Center value references are automatically translated into cloud variables. |
| Current workflow state | ✅ | State, expiration date, approvers, and approval statuses. |
| Workflow parameter values (space-level) | ✅ | Migrated with the workflow. |
| Document metadata and page parameters | ✅ | Migrated automatically via CCMA. |
| User and group references | ✅ | Mapped to cloud IDs automatically. |
| Page workflows | ❌ | Must be consolidated as space workflows before migration (see Step 2). |

---

## Step 1: Prepare your environment

### Install required versions

Update your Data Center instance to:

- [Comala Document Management for Data Center](https://marketplace.atlassian.com/apps/142/comala-document-management?hosting=datacenter&tab=overview) - see the [Version requirements](https://appfire.atlassian.net/wiki/spaces/CDMCCD/pages/3406004237/Migrate+from+Data+Center+to+Cloud+Forge#Version-requirements) above for the minimum version that matches your Confluence Data Center version.
- [Confluence Cloud Migration Assistant (CCMA)](https://marketplace.atlassian.com/apps/1219672/confluence-cloud-migration-assistant?hosting=datacenter&tab=overview) - latest version

### Set up your Confluence Cloud site

1. Create or confirm your Confluence Cloud site.
2. Install the **Forge version** of Comala Document Management for Cloud from the Atlassian Marketplace.
3. Install any other cloud apps you need.
4. Ensure you have **administrator permission** on both the Data Center instance and the Cloud site.

### Review your workflows

Assess your current CDM usage before migrating. In your Data Center instance:

Go to **Confluence Global Administration** > **Comala Document Management** > **Migration CDM Usage** to generate the following reports.

- **Space Workflows Report**: lists global and space workflows across your instance.
- **Page Workflows Report**: lists page workflows that need consolidation before migration.

![Migration CDM Usage page showing the available migration reports, including Space Workflows and Page Workflows.](/cms_trial/assets/cb35b292-0b2d-4211-bd31-7e0aeced98e9.png)

Some workflow features work differently in cloud. Use the [Workflow Translator for Cloud](https://appfire.atlassian.net/wiki/spaces/CDML/pages/649924970/Workflow+translator+for+cloud?utm_source=chatgpt.com) tool in your Data Center app to preview how each workflow translates to cloud-compatible JSON. The preview helps you identify supported workflow elements, elements that are adapted during migration, and elements that are omitted.

For details on which elements are translated and which aren't, see [Workflow elements translated from Data Center](/cms_trial/space/CDMC/2232485018/Workflow+elements+translated+from+data+center/).

For a comparison of Data Center and Cloud features, see [Product comparison](/cms_trial/space/CDMC/2192677102/Product+comparison/).

---

## Step 2: Consolidate page workflows

Page workflows are **not migrated** to the cloud. If your spaces use page workflows that you need to preserve, consolidate them into labeled space workflows before migration.

If you're not sure if you have page workflows, generate and check the **Page Workflows Report** from Step 1.

To generate the page workflows report:

1. Go to **Space tools** at the bottom-left corner of the page and select **Document management.**

   ![Space tools menu showing the Document management option.](/cms_trial/assets/d67aaa0b-ef8e-42e8-9b96-4be64331fee6.png)
2. Navigate to the *Document Management* tabandchoose **Page Workflows** from thedropdown menu.

   ![Document Management tab showing the Page Workflows option selected.](/cms_trial/assets/10c7c35c-5988-4614-91c0-308d043cde17.png)
3. For each page workflow, select **Consolidate** from the **Actions** menu.

   ![Document Management Dashboard showing the Consolidate action in the Actions menu.](/cms_trial/assets/1196bc95-7aa3-426d-a9ed-fc5a73516339.png)
4. Enter a label string; this becomes the content label filter.

   ![Consolidate workflow dialog showing the label field with a label string.](/cms_trial/assets/18faf7a7-7c5a-4e53-8164-e33c679db1a9.png)

The page workflow is removed from individual pages and added as a space workflow with the label condition.

### Bulk method (scripted)

For instances with many page workflows, use a script to consolidate in bulk.

Refer to [Consolidating page workflows for migration to the cloud](/cms_trial/space/CDMC/3446112260/Consolidating+Page+Workflows+for+Migration+to+the+Cloud/) for detailed steps for bulk page workflow consolidation.

---

## Step 3: Run the migration

We recommend migrating in small groups of spaces rather than all at once.

### Assess your apps

You can decide which apps need to be migrated to the cloud.

To assess your apps:

1. Go to **Confluence Global Administration** > **Migration Assistant** in your Data Center instance.

   ![Confluence Global Administration showing the Migration Assistant page.](/cms_trial/assets/05f9a3ad-91d4-40b3-9475-28a294382cb7.png)
2. Click **View app assessment** under *Assess your apps.*

   ![Migration Assistant showing the View app assessment option.](/cms_trial/assets/56ec3b9d-48c0-4266-909d-471011e6fe38.png)
3. Set Comala Document Management as **Needed in Cloud** using the Decision menu.

   ![App assessment page showing Comala Document Management marked as Needed in Cloud.](/cms_trial/assets/f0e0d980-e4a9-405b-bbf3-b86897f4707b.png)

1. Review other apps for cloud availability.
2. Click **Done.**

### Prepare your apps

**Connect** to your destination Cloud site and **install** apps marked as Needed in Cloud before you start the migration.

To prepare your apps,

1. Click **Begin preparing** under *Prepare your apps* in the Migration assistant page.

   ![Migration Assistant showing the Begin preparing option.](/cms_trial/assets/6531e52b-3bb6-45a4-8b43-60e50e6a802c.png)
2. Connect to your Cloud site and click **Continue**.
3. **Install** apps marked as Needed in Cloud.
4. **Agree to app migration** to allow the CCMA to transfer app data. Click **Done**.

   ![App preparation page showing the Agree to app migration step before continuing.](/cms_trial/assets/cee2c082-182c-4abb-9569-52f51fd279b8.png)

### Review users and email domains

1. Click **Review all email domains** in the *Migration Assistant Home.*

   ![Migration Assistant showing the Review all email domains option.](/cms_trial/assets/9524aea4-f197-4ebd-819a-5f5964243d6b.png)
2. Confirm all email addresses are valid and unique.
3. Set email domains as trusted or blocked. Review and click **Done**.

   ![Email domain review page showing trusted and blocked domain settings.](/cms_trial/assets/5185767a-599c-4950-826e-1694650fa62a.png)

### Create and configure a migration plan

1. Select **Migrate your data** on the *Migration Assistant* homescreen.
2. Click **Continue with Migration Assistant.**

   ![Migration Assistant showing the Continue with Migration Assistant button.](/cms_trial/assets/7622b777-c388-47d9-9a3b-eca5cd70c2d1.png)

1. Click **Connect to Cloud.**

   ![How it works page showing the migration steps and the Connect to Cloud button.](/cms_trial/assets/289bdbb3-6649-47a0-a2f2-ceb4191aeec1.png)

1. In the *Connect to your Cloud site* page:

- Name your migration.
- **Choose stage**: Testing or Production.
- **Connect** to the destination Cloud site (sign in as Site Administrator).
- **Select spaces** to include in your migration.
- **Choose what to migrate**: spaces, pages, attachments, users, groups, and vendor apps.

![Connect to your Cloud site page showing migration name, stage, destination site, and space selection.](/cms_trial/assets/a662380e-f0d5-4929-9e55-ba902d766fdf.png)

1. Review and click **Check for errors**.

![Migration summary page showing the Check for errors option before validation.](/cms_trial/assets/e87c58f9-8729-4378-bd68-70439dc0eec8.png)

### Run pre-migration checks

The migration assistant automatically runs a **Check for errors** for each of your systems, app versions, apps, spaces, users, and user group data

This includes specific **App vendor checks**.

**App vendor checks** are run for the apps marked as **Needed in Cloud**. Warnings can be viewed and, if necessary, resolved before proceeding with the migration. **Pre-Migration Workflow Assessment**: identifies workflows that aren't fully cloud-compatible and lists global and page workflows for each space.

Workflows with incompatible elements are still migrated: the incompatible elements are adapted or removed. You can review them in the Cloud after migration.

To run pre-migration checks,

1. Click **Continue** in the *App vendor checks* page.

![App vendor checks page showing the Continue button.](/cms_trial/assets/4e1d4dfa-9a2d-4213-a630-4dd32ce9a7cd.png)

1. In the pre-migration checks page, click **Review migration** if there are no blocking errors.

![Pre-migration checks results showing Review migration when no blocking errors are found.](/cms_trial/assets/a9ae6008-c5c8-4135-b8a8-15ff17971871.png)

1. With no blocking errors, choose **Run now** to start or **Save** the plan to run later.

![Migration review page showing the Run now and Save options.](/cms_trial/assets/6afc434e-93eb-4c6b-bf55-b479da080686.png)

Data is migrated in this order:

1. Global Workflows
2. Space Workflows and Page State
3. Document Activity and Metadata

### Monitor progress

#### Migration Dashboard

The migration includes an administrative dashboard for monitoring.

You can do the following:

- View real-time batch progress.
- See the status of each batch (Succeeded / Failed).
- **Retry only failed batches**: successfully migrated data is retained.

![Migration Dashboard showing batch progress and migration status for each batch.](/cms_trial/assets/32cc97f7-2313-45f2-8808-2b9222d70ef6.png)

There is no need to restart the entire migration or clear cloud data if a batch fails.

#### Migration Logs

Go to **Confluence Global Administration** > **Comala Document Management** > **Migration Logs**

In the Migration logs dashboard, you can:

- Monitor active migrations in real time.
- Review completed migrations with status badges (SUCCESS / FAILED).
- Search by migration name, transfer name, or status.

![Migration Logs page showing active and completed migrations with searchable status information.](/cms_trial/assets/29e53b34-65ab-426a-9b6b-0c2b782ef740.png)

---

## Step 4: After migration

After a successful migration, post-migration tasks include:

- Review of migrated space workflows identified in the CCMA precheck as not fully cloud-compatible. If required, these need to be edited to ensure the workflow elements are cloud-compatible and the workflow functionality meets your needs.
- If multiple workflows are active in a space, review the order in which the workflows are applied to ensure the correct workflow is applied to each document.

You can also edit pages to add the [Document metadata macro](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=CDMC&title=Document%20Metadata) to retrieve and display migrated metadata.

### Review enabled workflows

Reapply workflows in each space using the app space settings.

![Space Workflows tab showing where to enable or manage workflows after migration.](/cms_trial/assets/b6c50634-e46d-4b30-bfb2-9b4f341010ba.png)

Refer to [Apply workflows at the space level](/cms_trial/space/CDMC/2193033075/At+space+level/) for more details

### Edit workflows for cloud compatibility

Some workflows might have been identified as not fully cloud-compatible during the **Migration Assistant** vendor app checks or when using the Workflow Translator for Cloud tool. Review and edit these workflows to ensure the functionality meets your needs in Confluence Cloud:

- Open each flagged workflow in the **visual editor** or **code editor**
- **Review workflow triggers:** Cloud supports a different set of trigger events, conditions, and actions. Trigger events without a corresponding cloud event are not migrated.
- **Check unsupported conditions and actions:** If a trigger contains an unsupported condition, the entire trigger is omitted from the translation, and a migration message explains why. If a trigger contains an unsupported action, only that action is omitted. Review the translated workflow and add or update trigger actions as needed.
- **Review approval settings:** Check the migrated reviewer and assigner restrictions. If an approval does not allow reviewer assignment, its assigner restrictions are copied during migration but are not enforced in cloud. Review the migration warning and adjust the approval settings if needed.
- **Review value references:** Supported Data Center value references are automatically translated into cloud variables. References without a cloud equivalent remain unchanged and are reported as unmapped value references. Review these references in your migrated workflows and replace or remove unsupported references as needed. See [Migrate data center value references to cloud](/cms_trial/space/CDMC/3844177948/Migrate+data+center+value+references+to+cloud/) for details.

See: [Workflow elements translated from Data Center](/cms_trial/space/CDMC/2232485018/Workflow+elements+translated+from+data+center/)

### Adjust workflow states

If any documents have mismatched workflow states:

- **Per page**: use the Workflow State Dialog on each document.
- **In bulk**: Use the space settings to initialize states for all documents with an active workflow.

  ![Space workflow settings showing the option to initialize workflow states.](/cms_trial/assets/078035db-b75f-4a3b-8b07-c33ca9fee0c2.png)

### Verify metadata

Metadata is migrated automatically. To display it on a page, add the **Document Metadata Get** macro and specify the metadata name.

![Page showing the Document Metadata Get macro used to display migrated metadata.](/cms_trial/assets/a6e4fbb7-0972-40d4-8823-09a3235f510e.png)

The following types are preserved:

- Metadata from the Comala Metadata app
- Metadata set using the set-metadata trigger action
- Page-level workflow parameters

See: [Migrating Metadata Macros](/cms_trial/space/CDMC/2514452500/Migrating+Metadata+Macros/)

### Check document activity

The Document Activity report on each migrated page shows the full workflow activity migrated from Data Center, including the current workflow state and related activity.

### New capabilities available after migration

The current Cloud version introduces capabilities that were not available in the previous version:

- **Workflow Version Control**: [Global Workflows](/cms_trial/space/CDMC/2276786309/Global+workflows/) now keep a full version history. Administrators can view and revert to previous versions.
- **Advanced Approvals**: configure approval participation requirements and decision types, pre-assign reviewers, control who is eligible or excluded from reviewing, and restrict who can assign reviewers using eligible and excluded assigner settings.
- **Manual state override**: administrators can force a document into any workflow state, bypassing standard transitions. Overrides are logged in Document Activity.
- **Document Report CSV export**: export the space-wide Document Report with full metadata.
- **Document Activity CSV export**: export activity logs. State expiration events are now recorded.
- **Sequential trigger execution**: trigger actions now run in strict order, making dependent action pairs reliable (for example, labels run before restrictions).
- **Localization**: English (en-US) and Spanish (es-ES) are supported. Additional languages are planned.

The Cloud version built on Forge includes several behavioral changes compared to Data Center, including where workflow actions appear and how page workflows are applied. Review these before your team starts using the migrated content.

---

## Need help?

- Check the **Migration Dashboard** for batch-level status and retry options.
- Review the **Migration Logs** for detailed diagnostics.
- [Contact Appfire Support](https://appfire.atlassian.net/servicedesk/customer/portal/11) - include migration logs or a support package with your request.
- For complex instances (large data sets, multiple products), see the [Atlassian Migration Guide](https://www.atlassian.com/migration/plan/cloud-guide).

**Do not uninstall the app** as a troubleshooting step. Uninstalling removes app data. If a reinstall is required, please contact Atlassian Support to recover data within their retention period.