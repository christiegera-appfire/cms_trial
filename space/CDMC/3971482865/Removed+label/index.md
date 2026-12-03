# Removed label

## Overview

The **Removed Label** condition checks whether the label removed from a page matches one or more specified labels.

You can use this condition only with the `on-label-removed` trigger event.

### Configure the condition

Choose an operator and enter one or more labels:

- **Equals**: The condition is met if the removed label matches any of the specified labels.
- **Not equals**: The condition is met if the removed label doesn't match any of the specified labels.

## Example: `removed-label` with the `on-label-removed` event

In this example, a workflow trigger removes the `pending-approval` label from a page when the `needs-review` label is removed.

```json
"triggers": [
    {
      "event": "on-label-removed",
      "conditions": [
        {
          "removed-label": {
            "operator": "equals",
            "value": [
              "needs-review"
            ]
          }
        }
      ],
      "actions": [
        {
          "action": "remove-labels",
          "labels": [
            "pending-approval"
          ],
          "children": false
        }
      ]
    }
  ]
```

The **Removed Label** condition checks whether the label removed from the page is `needs-review`. If this label is removed, the **Remove Labels** action removes the `pending-approval` label from the current page. If any other label is removed, the action doesn't run.