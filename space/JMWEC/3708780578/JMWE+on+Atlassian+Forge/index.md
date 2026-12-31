# JMWE on Atlassian Forge

![icon-feature-announcement-blue-light.png](/cms_trial/assets/88909be8-bb21-4e4e-a1b1-e525930ce59a.png)

## **What is happening**

JMWE for Jira Cloud has moved to [**Forge**](https://developer.atlassian.com/platform/forge/), Atlassian’s next-generation platform for cloud apps. Forge apps run natively on Atlassian’s cloud infrastructure, so they share the same security, compliance, and reliability as Jira itself. Appfire is bringing JMWE and our other cloud apps to Forge so that you get these benefits as the platform develops.

![icon-feature-align-blue-light.png](/cms_trial/assets/29a39ec9-839e-44a8-be8a-1d2957ed643c.png)

## **What this means for JMWE**

JMWE Cloud moved to Atlassian Forge in phases, which completed by the **end of 2026**. For most customers, the move was automatic, and JMWE looks and works the way it did before the move. The information in this section details what experienced JMWE administrators should expect.

⚠️ Impersonation does not work on Forge as it did on Connect. **See below** for steps on updating ‘Run as’ configurations in your post functions.

⚠️ After the move, Data Center to Cloud [migrations](/cms_trial/space/JMWEC/466288660/Migrating+JMWE/) using **Configuration Manager for Jira (CMJ)** will no longer be supported. Cloud-to-cloud deployments will still be available.

![icon-feature-reliability-blue-light.png](/cms_trial/assets/31e04955-18ad-461c-b246-53f42881b744.png)

## Enhancements on Forge

**Runs natively on Atlassian’s cloud.** All JMWE processing happens within Atlassian’s infrastructure, covered by the same security and compliance standards you already rely on for Jira!

**Expanded logs in one place.** More detailed JMWE logs are available in the standard Atlassian administration interface, so troubleshooting is faster and easier.

## **What you need to do**

Take a moment to check the steps below. If none of them apply to you, you don’t need to do anything, and JMWE keeps working as usual after the move!

![icon-feature-my-activity-blue-light.png](/cms_trial/assets/a3f4e5df-cae0-4d47-983c-0624fd6ed5d7.png)

## All users

### 1. Monitor

![icon-feature-processes-blue-light.png](/cms_trial/assets/eaecdb41-7935-4cbb-8569-a9e3a8161098.png)

For most users, no action is needed. After the move, check that your automations keep working as expected.

### 2. Review Event-based actions

![icon-feature-charge-blue-light.png](/cms_trial/assets/2418fa44-83be-44c4-882b-e55d86db5f94.png)

The **Work item property Added and Deleted** event trigger isn’t available on Forge. If you’re using these triggers, review those Event-based actions before your site moves and remove them or adjust your setup. Our [Support team](https://support.appfire.com/) is happy to help you find the best approach.

### 3. Replace deprecated post functions

![icon-feature-inefficiency-blue-light.png](/cms_trial/assets/89493753-3b08-4835-96f0-af78996e8354.png)

Some post functions have been deprecated for several years and have long-standing replacements. These are now retired from the app with the release of JMWE on Forge. If you still use any, [switch to their replacements](/cms_trial/space/JMWEC/2104656018/Migrating+to+current+post+functions/) before your site moves.

### 4. Update post function ‘Run as’ configurations

![icon-feature-contract-blue-light.png](/cms_trial/assets/32865347-1876-445b-876f-0f7e5661ee6b.png)

User impersonation does not work the same in Forge as it did in Connect; this may cause warnings or errors for any post functions configured to ‘Run as’ specific types of users (JSM guests, for example). If you see warnings, review the related post function and update the ‘Run as’ configuration to use a different account.

![icon-feature-contractor-blue-light.png](/cms_trial/assets/19a08e32-ca65-4a06-9e48-5e5cc5c0cc87.png)

## Advanced users

### 1. Declare egress URLs

![icon-feature-cloud-blue-light.png](/cms_trial/assets/917f7c77-3195-4132-86ca-23b4339d82ce.png)

If your scripted extensions call external systems, for example with [callREST](/cms_trial/space/JMWEC/465242995/callRest/), add those URLs to the allowlist in [General settings](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=jmwec&title=General%20settings&linkCreation=true&fromPageId=3708780578&unresolvedPageRef=relative). This lets your integrations keep working after the move.

**Why this matters**: JMWE Cloud is working towards **Atlassian Enterprise Certified (AEC)** status. AEC apps only send data to destinations a customer approves. When you declare your URLs now, your external calls keep working, and you’re ready for that next step.

### 2. Nunjucks fixes

![icon-feature-cloud-blue-light.png](/cms_trial/assets/f4a1e86a-4055-4775-85ae-7547454bea48.png)

If your script makes use of `insightFieldValue`, this behavior was previously broken and has been fixed on Forge. However, existing scripts will need to be updated to pass a `true` parameter in order to retain the way it was working previously. For example, `insightFieldValue("customfield_XXXXX", true)`.