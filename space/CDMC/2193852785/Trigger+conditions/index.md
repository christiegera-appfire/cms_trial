# Trigger conditions

## Overview

One or more `"conditions"` can be set for a trigger event in the workflow. Adding a condition to a workflow trigger is optional.

When you add a condition to a trigger, it becomes a requirement for the trigger to execute its [actions](/cms_trial/space/CDMC/2192870598/Trigger+actions/). When the named workflow event occurs, the trigger checks that any required condition is met before executing one or more actions.

## Conditions

Adding a condition to a trigger defines a requirement that must be met before the trigger executes the specified actions.

The available conditions are:

### **State conditions**

- [**State**](https://appfire.atlassian.net/wiki/spaces/CDMCCD/pages/2060649008?utm_source=chatgpt.com) – Checks whether the document is in a specified workflow state.
- [**Initial**](https://appfire.atlassian.net/wiki/spaces/CDMCCD/pages/2060649017?utm_source=chatgpt.com) – Checks whether the document is in the workflow's initial state.
- [**Final**](https://appfire.atlassian.net/wiki/spaces/CDMCCD/pages/2060780102?utm_source=chatgpt.com) – Checks whether the document is in the workflow's final state.
- [**First loop**](https://appfire.atlassian.net/wiki/spaces/CDMCCD/pages/2586673153?utm_source=chatgpt.com) – Controls how often the `on-change-state` trigger runs. When set to `true`, the trigger runs only the first time the document enters the state. When set to `false`, it runs every time.

### **Label conditions**

- [**Has label**](https://appfire.atlassian.net/wiki/spaces/CDMCCD/pages/3784572942?utm_source=chatgpt.com) – Checks whether a page has one or more specified labels. You can use this condition with any trigger event.
- [**Added label**](/cms_trial/space/CDMC/3972071727/Added+label/) – Checks whether the label added to a page matches any of the specified labels. You can use this condition only with the `on-label-added` trigger event.
- [**Removed label**](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=cdmc&title=Removed%20label&linkCreation=true&fromPageId=2193852785) – Checks whether the label removed from a page matches any of the specified labels. You can use this condition only with the `on-label-removed` trigger event.

### **Other conditions**

- [**Approval name**](https://appfire.atlassian.net/wiki/spaces/CDMCCD/pages/3853353108?utm_source=chatgpt.com) – Checks whether an approval matches a specified name. Use this condition with approval-related trigger events.
- [**File name**](https://appfire.atlassian.net/wiki/spaces/CDMCCD/pages/3860594689/File+name?utm_source=chatgpt.com) – Checks whether the attachment name matches the specified file names. Use this condition with supported attachment-related trigger events.Boolean condition values `true` and `false` are entered in the code editor **without** quotation marks; for example, `"final":true`.