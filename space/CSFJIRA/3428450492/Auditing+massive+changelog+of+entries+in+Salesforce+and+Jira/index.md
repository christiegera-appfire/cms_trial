# Auditing massive changelog of entries in Salesforce and Jira

This troubleshooting article addresses issues where the **Connector for Salesforce & Jira** causes a massive influx of changelog entries in Jira, potentially impacting system performance. This behavior often occurs even when no manual changes are made in Salesforce or when the Jira ticket is closed.

### **Summary**

The article covers two primary scenarios:

1. **Massive Changelog Influx:** A single Jira issue receiving tens of thousands of updates (e.g., over 141,000 entries).
2. **Redundant Bulk Push Operations:** Multiple simultaneous push operations from Salesforce to the same Jira issue ID.

---

### **Scenario 1: Massive Changelog Influx on Jira Issues**

**Problem/Context:**  
Extreme volume of events and changelog entries on specific Jira issues is observed. These updates may persist for hours and occur even if the Jira ticket is in a "Closed" status.

**Cause:**  
This is typically triggered by an **Automatic Pull** setting or an **Apex Trigger** in Salesforce that continuously fires updates to Jira based on the configured field bindings.

**Solution:**

- **Disable Automatic Pull:** Navigate to the specific association in the connector settings and disable the "Automatic Pull" feature to stop Salesforce from pushing updates automatically.
- **Unlink the Ticket:** If the updates are no longer required for a specific issue, unlinking the Jira ticket from the Salesforce record will immediately stop the influx.
- **Review Salesforce History:** Check the Salesforce record's history for any background processes or system updates occurring at the time of the influx.

---

### **Scenario 2: Redundant Bulk Push Operations**

**Problem/Context:**  
Logs show multiple "bulk push start" entries for the same Jira issue ID within seconds of each other.

**Cause:**  
Redundancy in **Apex Trigger** implementation or Salesforce **Flows/Automations** that trigger the `pushUpdatesToJira()` API multiple times for a single record update.

**Solution/Workaround:**

1. **Audit Apex Triggers:** Review your Salesforce Apex Triggers for any code that calls the Jira Connector API. Ensure there is no redundant logic causing multiple calls.

   - *Code to look for:*

   ```java
   trigger CaseUpdatedTrigger on Case (after update) {
       JCFS.API.pushUpdatesToJira();
   }
   ```
2. **Check Jira Automations:** Verify if any Jira Automations are updating fields that are mapped back to Salesforce, potentially creating a loop.
3. **Workflow Post-Functions:** Inspect Jira workflow post-functions to ensure they are not triggering unnecessary updates upon transition.
4. **Validation Errors:** Check for `JiraValidationException` in logs, which may indicate that the connector is repeatedly trying to push data that fails Jira's field validation (e.g., "Specify a valid value for Case Severity").

---

### **Related Resources**

- [Configure Automatic Pull from Salesforce](/cms_trial/space/CSFJIRA/1873446010/Configure+Automatic+Pull+from+Salesforce/)
- [Configure Workflow Post-Functions in Jira](/cms_trial/space/CSFJIRA/1873969278/Configure+workflow+post+functions+in+Jira/)