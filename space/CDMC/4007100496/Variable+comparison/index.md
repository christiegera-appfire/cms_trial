# Variable comparison

## Overview

The **Variable comparison** condition in Comala Document Management for Cloud checks a variable's current value against one or more specified values to determine whether a workflow trigger executes its actions.

For example, you can use this condition to run a trigger only when a page's Department metadata is set to `Legal`.

You can compare single values or lists of values using the **Equals** and **Not equals** operators. The condition supports variables from different sources, including workflow parameters, metadata, page properties, content fields, and labels.

## Configure the condition

To add a Variable comparison condition to a workflow trigger:

1. Add a condition to the trigger and select **Variable** from the condition list.
2. In the variable field, enter the CDM variable you want to evaluate. Use the complete variable syntax, for example, `@Metadata['Department']@` or `@Content.Title@`.
3. Select an operator:

   - **Equals**: The condition is met when the variable value matches one of the comparison values.
   - **Not equals**: The condition is met when the variable value doesn't match any of the comparison values.
4. Enter one or more comparison values. You can enter literal values or references to other variables.

For example, if the variable is `@Metadata['Department']@` and the comparison value is `Legal`:

- **Equals** is met when the Department metadata value is `Legal`.
- **Not equals** is met when the Department metadata value is anything other than `Legal`.

The condition is evaluated when the workflow trigger runs, using the values available in the workflow context.

![image-20261210-061035.png](/cms_trial/assets/bbd6883c-4e05-48c9-9168-2fb5dfe1d5a5.png)

For information about variable types and syntax, see [Variables](/cms_trial/space/CDMC/3842114162/Variables/).

## Example: Display a message when a label is added to a Legal document

You can use the Variable comparison condition to execute a workflow action only when a page's metadata matches a specified value.

For this example, add a CDM Metadata macro to the page with a field named **Department** and set its value to `Legal`.

Configure a workflow trigger to listen for the **On label added** event. Add a Variable comparison condition with the following settings:

| **Field** | **Value** |
| --- | --- |
| Variable | `@Metadata['Department']@` |
| Operator | Equals |
| Comparison values | `Legal` |

![image-20261210-093626.png](/cms_trial/assets/864452bd-f869-406f-969c-087f239e1b34.png)

Add a [**Set Message**](/cms_trial/space/CDMC/2193853008/set-message/) action to the trigger and configure the following parameters:

| **Field** | **Value** |
| --- | --- |
| Type | Info |
| Body | This document is assigned to the Legal department and is ready for legal review. |
| Title | Legal review required |

![image-20261210-093759.png](/cms_trial/assets/07107f8f-4337-49f0-98d0-39493bdd6374.png)

When a label is added to a page whose Department metadata is set to `Legal`, the condition is met and the trigger displays the informational message. For pages with a different Department value, the condition isn't met and the message isn't displayed.

The following workflow markup shows the complete trigger configuration:

```json
{
  "triggers": [
    {
      "event": "on-label-added",
      "conditions": [
        {
          "variable": {
            "name": "@Metadata['Department']@",
            "operator": "equals",
            "value": [
              "Legal"
            ]
          }
        }
      ],
      "actions": [
        {
          "action": "set-message",
          "type": "info",
          "body": "This document is assigned to the Legal department and is ready for legal review.",
          "title": "Legal review required"
        }
      ]
    }
  ]
}
```

In this example, the `on-label-added` event runs when a label is added to a page. The Variable comparison condition checks whether the page's Department metadata value is `Legal`.

If the condition is met, the `set-message` action displays the informational message on the page. If the Department metadata has a different value, the condition isn't met and the action isn't executed.

![image-20261210-093058.png](/cms_trial/assets/6d46bef0-bded-421c-b906-daf9ccd3f698.png)

## Comparison behavior

The Variable comparison condition uses the following rules when comparing values:

- Matching is case-insensitive.
- Leading and trailing spaces are ignored.
- The order of comparison values doesn't affect the result.
- If a comparison-side variable returns a list, CDM includes each item in the comparison.
- Nested comparison lists are flattened before comparison.
- Commas are treated as part of a value and don't separate it into multiple values.

The **Equals** and **Not equals** operators determine whether the condition is met:

- **Equals**: The condition is met when every non-empty value returned by the variable matches at least one comparison value.
- **Not equals**: The condition is met when one or more non-empty values returned by the variable don't match any comparison value.

For example, if the variable returns `Finance` and the comparison values are `Legal` and `Finance`:

- **Equals**: The condition is met because `Finance` matches one of the comparison values.
- **Not equals**: The condition isn't met because `Finance` matches a comparison value.

## Variable comparison examples

The following examples show how the condition evaluates a variable's value against one or more comparison values. They include single values, lists, and nested lists.

| **Variable value** | **Operator** | **Comparison values** | **Result** | **Explanation** |
| --- | --- | --- | --- | --- |
| `Policy` | Equals | `['Example', ['Policy', 'Procedure', 'Report']]` | True | The variable value matches a value in the nested comparison list. |
| `Finance` | Equals | `['Legal', 'Finance']` | True | The variable value matches one of the comparison values. |
| `Sales` | Equals | `['Legal', 'Finance']` | False | The variable value doesn't match any comparison value. |
| `Sales` | Not equals | `['Legal', 'Finance']` | True | The variable value doesn't match any comparison value. |
| `['policy', 'review-required', 'confidential']` | Equals | `['Example', ['policy', 'review-required', 'approved', 'confidential']]` | True | Every variable value is present among the comparison values. Extra comparison values don't affect the result. |
| `['policy', 'review-required', 'confidential']` | Equals | `['Example', ['policy', 'approved', 'confidential']]` | False | The value `review-required` is missing from the comparison values. |
| `['policy', 'review-required', 'confidential']` | Not equals | `['Example', ['policy', 'approved', 'confidential']]` | True | At least one variable value, `review-required`, isn't present among the comparison values. |
| `['policy', 'review-required', 'confidential']` | Equals | `['review-required', ['policy', 'confidential']]` | True | Comparison values are flattened, so their order and grouping don't affect the result. |
| `['policy', 'review-required', 'confidential']` | Equals | `['policy', 'review-required', 'confidential', ['policy', 'approved', 'confidential']]` | True | Every variable value is present. Duplicate and extra values are allowed. |
| `[' LEGAL ', 'Finance']` | Equals | `['legal', ' finance ']` | True | Matching ignores letter case and leading or trailing spaces. |
| `policy,restricted` | Equals | `['policy']` | False | A comma is part of the value and doesn't separate it into multiple values. |
| `policy,restricted` | Equals | `['POLICY,RESTRICTED']` | True | The complete value matches after case normalization. |

## Compare with another variable

You can use another CDM variable as a comparison value instead of entering a literal value. This lets you compare values retrieved dynamically from different sources.

For example, you can compare a page's Department metadata against a workflow parameter:

| **Field** | **Value** |
| --- | --- |
| Variable | `@Metadata['Department']@` |
| Operator | Equals |
| Comparison values | `@Parameter['Required Department']@` |

When the workflow trigger runs, CDM resolves both variables and compares their values.

The comparison variable can return a single value or a list of values. When it returns a list, CDM includes each item in the comparison. Nested lists are flattened before comparison.

The following examples show how the condition evaluates values returned by another variable:

| **Variable value** | **Operator** | **Comparison variable values** | **Result** | **Explanation** |
| --- | --- | --- | --- | --- |
| `Legal` | Equals | `['Sales', ['Legal', 'Finance']]` | True | The comparison values include `Legal`. |
| `['Legal', 'Finance']` | Equals | `['Operations', ['Finance', 'Legal']]` | True | Both variable values are present among the comparison values. |
| `['Legal', 'Finance']` | Not equals | `['Operations', ['Legal']]` | True | `Finance` isn't present among the comparison values. |

## Empty and unavailable values

The Variable comparison condition handles empty and unavailable values differently:

- **Empty list:** If the variable being evaluated resolves to an empty list, **Equals** isn't met and **Not equals** is met. For example, if a page has no labels, `@Content.Labels@` can resolve to an empty list.
- **Empty value:** If both the variable and the comparison values resolve to empty scalar values, the comparison is skipped. Neither **Equals** nor **Not equals** is met.
- **Empty value in a comparison list:** An empty scalar value doesn't match an empty value contained in a comparison list. In this case, **Equals** isn't met and **Not equals** is met.
- **Unresolved variable:** If the variable being evaluated cannot be resolved, neither **Equals** nor **Not equals** is met.
- **No comparison values:** If the comparison values resolve to an empty list, neither **Equals** nor **Not equals** is met.

Empty entries within a list are ignored. If a comparison-side variable cannot be resolved, it doesn't contribute a comparison value. CDM still evaluates the other configured comparison values.