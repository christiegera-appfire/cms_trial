# JMWE on Atlassian Forge

Image — asset pipeline pending  
icon-feature-announcement-blue-light.png

## **What is happening**

JMWE for Jira Cloud has moved to [**Forge**](https://developer.atlassian.com/platform/forge/), Atlassian’s next-generation platform for cloud apps. Forge apps run natively on Atlassian’s cloud infrastructure, so they share the same security, compliance, and reliability as Jira itself. Appfire is bringing JMWE and our other cloud apps to Forge so that you get these benefits as the platform develops.

Image — asset pipeline pending  
icon-feature-align-blue-light.png

## **What this means for JMWE**

JMWE Cloud moved to Atlassian Forge in phases, which completed by the **end of 2026**. For most customers, the move was automatic, and JMWE looks and works the way it did before the move. The information in this section details what experienced JMWE administrators should expect.

⚠️ Impersonation does not work on Forge as it did on Connect. **See below** for steps on updating ‘Run as’ configurations in your post functions.

⚠️ After the move, Data Center to Cloud [migrations](/cms_trial/space/JMWEC/466288660/Migrating+JMWE/) using **Configuration Manager for Jira (CMJ)** will no longer be supported. Cloud-to-cloud deployments will still be available.

Image — asset pipeline pending  
icon-feature-reliability-blue-light.png

## Enhancements on Forge

**Runs natively on Atlassian’s cloud.** All JMWE processing happens within Atlassian’s infrastructure, covered by the same security and compliance standards you already rely on for Jira!

**Expanded logs in one place.** More detailed JMWE logs are available in the standard Atlassian administration interface, so troubleshooting is faster and easier.

## **What you need to do**

Take a moment to check the steps below. If none of them apply to you, you don’t need to do anything, and JMWE keeps working as usual after the move!

Image — asset pipeline pending  
icon-feature-my-activity-blue-light.png

## All users

### 1. Monitor

Image — asset pipeline pending  
icon-feature-processes-blue-light.png

For most users, no action is needed. After the move, check that your automations keep working as expected.

### 2. Review Event-based actions

Image — asset pipeline pending  
icon-feature-charge-blue-light.png

The **Work item property Added and Deleted** event trigger isn’t available on Forge. If you’re using these triggers, review those Event-based actions before your site moves and remove them or adjust your setup. Our [Support team](https://support.appfire.com/) is happy to help you find the best approach.

### 3. Replace deprecated post functions

Image — asset pipeline pending  
icon-feature-inefficiency-blue-light.png

Some post functions have been deprecated for several years and have long-standing replacements. These are now retired from the app with the release of JMWE on Forge. If you still use any, [switch to their replacements](/cms_trial/space/JMWEC/2104656018/Migrating+to+current+post+functions/) before your site moves.

### 4. Update post function ‘Run as’ configurations

Image — asset pipeline pending  
icon-feature-contract-blue-light.png

User impersonation does not work the same in Forge as it did in Connect; this may cause warnings or errors for any post functions configured to ‘Run as’ specific types of users (JSM guests, for example). If you see warnings, review the related post function and update the ‘Run as’ configuration to use a different account.

Image — asset pipeline pending  
icon-feature-contractor-blue-light.png

## Advanced users

### 1. Declare egress URLs

Image — asset pipeline pending  
icon-feature-cloud-blue-light.png

If your scripted extensions call external systems, for example with [callREST](/cms_trial/space/JMWEC/465242995/callRest/), add those URLs to the allowlist in [General settings](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=jmwec&title=General%20settings&linkCreation=true&fromPageId=3708780578&unresolvedPageRef=relative). This lets your integrations keep working after the move.

**Why this matters**: JMWE Cloud is working towards **Atlassian Enterprise Certified (AEC)** status. AEC apps only send data to destinations a customer approves. When you declare your URLs now, your external calls keep working, and you’re ready for that next step.

### 2. Nunjucks fixes

Image — asset pipeline pending  
icon-feature-cloud-blue-light.png

If your script makes use of `insightFieldValue`, this behavior was previously broken and has been fixed on Forge. However, existing scripts will need to be updated to pass a `true` parameter in order to retain the way it was working previously. For example, `insightFieldValue("customfield_XXXXX", true)`.