# Troubleshooting "Unknown Error" in Jira Cloud Connector for Salesforce Associations

## Summary

- When attempting to view or manage Salesforce associations for a specific Jira issue, the user interface displays an "Unknown Error."
- This issue typically occurs when the underlying association data contains an invalid Salesforce object ID, such as an "undefined" or malformed ID.
- This article covers the identification of the invalid ID and the steps to rectify the association using Jira's REST API and the Connector's Associate API.

## Symptoms

- The *Salesforce* panel in a Jira ticket fails to load and displays an `Unknown Error`.
- Users cannot see, add, or remove associations for the affected issue.
- Calling the Connector's public API directly returns the following error:

```json
    {
      "message": "Unknown error!",
      "details": "Salesforce object ID must be either 18 chars or 15 chars.",
      "success": false
    }
```

## Cause

The error is caused by a safety check in the Connector's API that validates the length of Salesforce object IDs. If an association record contains an ID that is not exactly 15 or 18 characters, such as the string "undefined", the API call fails. This prevents the UI from rendering the associations list.

## Solution

To resolve this, you must identify the corrupted association data stored in Jira's entity properties and then overwrite it with valid data using the Connector's REST API.

### Identify the corrupted association

1. Open your web browser and access the following URL directly. Replace `<jira-domain>` and `<issue-key>` with the right details:

   ```text
   https://<jira-domain>.atlassian.net/rest/api/2/issue/<issue-key>/properties/com.servicerocket.jira.cloud.issue.salesforce.associations
   ```

   ⚠️ Do not use the URL above for any other scenario.
2. Examine the JSON response. Look for an entry in the associations object where the key is "undefined" or does not match a valid 15- or 18-character Salesforce ID.

**Example of corrupted data:**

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

### Rectify the associations

Once you have identified the valid Salesforce IDs from the previous step, use the Connector's Bulk associations API to overwrite the associations and clear the corrupted entry.

1. Prepare a POST request to the following endpoint:

   ```text
   https://sfjc.integration.appfire.app/external/api/associations?jiraIssueId=<issue-id>&replace=true
   ```

   ℹ️ Ensure that `replace=true` is used to overwrite the association data, which remove the corrupted association

1. Use the following JSON payload structure, including only the valid Salesforce IDs found in the previous section:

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

You can find your `jiraIssueId` (the numeric ID) by looking at the `id` field in the [Jira issue's standard REST API response](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/#api-rest-api-3-issue-issueidorkey-get).

1. Execute the Bulk associations REST API.
2. Refresh the Jira issue page. The *Salesforce* panel loads correctly and shows only the valid associations.

## Related information

- [Bulk associations: POST /external/api/associations](/cms_trial/space/CSFJIRA/1854374644/Bulk+associations%3A+POST+%2Fexternal%2Fapi%2Fassociations/)
- <https://appfire.atlassian.net/wiki/spaces/477986818/pages/2560557606>
- <https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/#about>