# on attachment changed

## Overview

The `on-attachment-changed` trigger event runs when an attachment is added, updated, or removed from a page. Use this event to automate workflow actions in response to attachment changes.

The event fires once for each affected attachment, including when multiple attachments change in one operation.

You can add the [**File Name**](/cms_trial/space/CDMC/3862626334/File+name/) condition to restrict the trigger to specific attachments.

![image-20261210-102809.png](/cms_trial/assets/dd4d384f-b3b9-4013-9c8f-fa217f27960a.png)

## Example: `on-attachment-changed` event

In this example, a workflow trigger adds the `review-document-changed` label to a page whenever an attachment named `review.pdf` is added, updated, or removed.

```json
"triggers": [
    {
      "event": "on-attachment-changed",
      "conditions": [
        {
          "file-name": {
            "operator": "equals",
            "value": [
              "review.pdf"
            ]
          }
        }
      ],
      "actions": [
        {
          "action": "add-labels",
          "labels": [
            "review-document-changed"
          ],
          "children": false
        }
      ]
    }
  ]
```

The **File Name** condition restricts the trigger to `review.pdf`. When `review.pdf` is added, updated, or removed, the condition is met, and the [**Add Labels**](/cms_trial/space/CDMC/2193458799/add-labels/) action adds the `review-document-changed` label to the current page.