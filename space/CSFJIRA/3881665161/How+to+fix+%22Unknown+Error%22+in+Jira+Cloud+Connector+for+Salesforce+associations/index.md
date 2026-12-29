# How to fix "Unknown Error" in Jira Cloud Connector for Salesforce associations

## Summary

When you try to view or manage Salesforce associations for a specific Jira issue, the user interface displays an `Unknown Error` message.

This issue typically occurs when the underlying association data contains an invalid Salesforce object ID, such as `undefined` or a malformed ID.

This article explains how to identify the invalid ID and fix the association using Jira's REST API and the Connector's Associate API.

## Symptoms

- The *Salesforce* panel in a Jira issue fails to load and displays an `Unknown Error`.
- You can't see, add, or remove associations for the affected issue.
- Calling the Connector's public API directly returns the following error:

```json
    {
      "message": "Unknown error!",
      "details": "Salesforce object ID must be either 18 chars or 15 chars.",
      "success": false
    }
```

## Cause

A safety check in the Connector's API validates the length of Salesforce object IDs. If an association record contains an ID that isn't exactly 15 or 18 characters, such as the string `undefined`, the API call fails. This prevents the user interface from displaying the associations list.

## Solution

To resolve this, identify the corrupted association data stored in Jira's entity properties, and then overwrite it with valid data using the Connector's REST API.

### Identify the corrupted association

1. Open your web browser and go to the following URL. Replace `<jira-domain>` and `<issue-key>` with your own values:

   ```text
   https://<jira-domain>.atlassian.net/rest/api/2/issue/<issue-key>/properties/com.servicerocket.jira.cloud.issue.salesforce.associations
   ```

   ⚠️ Don't use this URL for any other scenario.
2. Examine the JSON response. Look for an entry in the associations object where the key is `undefined` or doesn't match a valid 15- or 18-character Salesforce ID.

The following example shows corrupted data:

```text
        {
          "key": "com.servicerocket.jira.cloud.issue.salesforce.associations",
          "value": {
            "associations": {
              "500RM00000DqWNhYAN": { "son": "Case", ... },
              "undefined": { "son": "Case", ... }, // Corrupted entry
              "500RM00000Elqj4YAB": { "son": "Case", ... }
            },
            "ids": "500RM00000DqWNhYAN 500RM00000Elqj4YAB",
            "types": "Case"
          }
        }
```

### Fix the associations

After you identify the valid Salesforce IDs in the previous step, use the Connector's Bulk associations API to overwrite the associations and clear the corrupted entry.

1. Prepare a POST request to the following endpoint:

   ```text
   https://sfjc.integration.appfire.app/external/api/associations?jiraIssueId=<issue-id>&replace=true
   ```

   ℹ️ Make sure you use `replace=true` to overwrite the association data, which removes the corrupted association.

1. Use the following JSON payload structure, including only the valid Salesforce IDs you found in the previous section:

```json
    {
      "jiraIssueId": "YOUR_JIRA_ISSUE_ID",
      "associations": [
        {
          "salesforceObjectId": "500RM00000DqWNhYAN",
          "salesforceObjectName": "Case"
        },
        {
          "salesforceObjectId": "500RM00000Elqj4YAB",
          "salesforceObjectName": "Case"
        }
      ]
    }
```

You can find your `jiraIssueId` (the numeric ID) in the `id` field of the [Jira issue's standard REST API response](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/#api-rest-api-3-issue-issueidorkey-get).

1. Send the Bulk associations REST API request.
2. Refresh the Jira issue page. The *Salesforce* panel loads correctly and shows only the valid associations.

## Related information

- [Bulk associations: POST /external/api/associations](/cms_trial/space/CSFJIRA/1854374644/Bulk+associations%3A+POST+%2Fexternal%2Fapi%2Fassociations/)
- <https://appfire.atlassian.net/wiki/spaces/477986818/pages/2560557606>
- <https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/#about>