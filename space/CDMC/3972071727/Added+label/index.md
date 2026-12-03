# Added label

## Overview

The **Added Label** condition checks whether the label added to a page matches one or more specified labels.

You can use this condition only with the `on-label-added` trigger event.

### Configure the condition

Choose an operator and enter one or more labels:

- **Equals**: The condition is met if the added label matches any of the specified labels.
- **Not equals**: The condition is met if the added label doesn't match any of the specified labels.

## Example: `added-label` with the `on-label-added` event

In this example, a workflow trigger adds the `needs-review` label to a page when the `policy` or `procedure` label is added.

```json
"triggers": [
  {
    "event": "on-label-added",
    "conditions": [
      {
        "added-label": {
          "operator": "equals",
          "value": [
            "policy",
            "procedure"
          ]
        }
      }
    ],
    "actions": [
      {
        "action": "add-labels",
        "labels": [
          "needs-review"
        ],
        "children": false
      }
    ]
  }
]
```

The **Added Label** condition checks whether the label added to the page is `policy` or `procedure`. If either label is added, the **Add Labels** action adds the `needs-review` label to the current page. If any other label is added, the action doesn't run.

## 