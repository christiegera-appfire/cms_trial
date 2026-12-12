# Workflow elements translated from data center

## Overview

Comala Document Management Cloud workflows have different features and functionality. When using the Atlassian Confluence Cloud Migration Assistant to migrate to Confluence Cloud or using the **Workflow Translator for Cloud,** some hosted workflow elements are not translated to a cloud-compatible workflow:

## Workflow elements translated to cloud-compatible JSON

Workflow Translator for Cloud translates the following elements and their parameters of the hosted app workflow into cloud-compatible code.

Data Center value references are automatically translated into their equivalent cloud variables during migration. For a complete list of supported translations and references that require attention after migration, see [Migrate data center value references to cloud](/cms_trial/space/CDMC/3844177948/Migrate+data+center+value+references+to+cloud/).

- Workflow

  - name
  - description (if present)
  - **workflow parameters** 6.18.0+
  - **state**

    - name
    - description (if present)
    - final
    - color
    - due date 6.18.0+
  - **state transitions**

    - select\*
    - approved
    - rejected
    - updated
    - expired
  - **Approval**

    - name
    - description (if present)
    - approve button label (if present)
    - reject button label (if present)
    - credentials 6.18.0+
    - minimum 6.18.0+
    - assignable 6.18.0+
    - user 6.18.0+
    - group 6.18.0+
    - selectedapprover and selectedapprovers 6.18.0+
    - `exclude` – reviewer exclusions 9.2.0+ / 10.2.0+
    - `allowedassignusers` – users allowed or excluded from assigning reviewers 9.2.0+ / 10.2.0+
    - `allowedassigngroups` – groups allowed or excluded from assigning reviewers 9.2.0+ / 10.2.0+
  - **trigger** v7.6.3+

    - Workflow triggers are translated when their events have corresponding cloud events.
    - If a trigger contains an unsupported condition, the entire trigger is omitted from the translation. A migration message identifies the trigger and the unsupported condition.
    - Unsupported trigger actions are omitted from the translated workflow. Review the translated triggers and add supported actions as needed.

The **submit** transition is not translated directly. When present in the hosted app workflow, it is created in the cloud-compatible JSON code template as a `"select"` transition with a single destination state.

## What is not translated to cloud-compatible code?

Unsupported workflow elements are excluded from the cloud-compatible JSON code translation.

In the cloud, **unsupported workflow parameters** include

For the workflow

- `header` parameter
- `footer` parameter

For a workflow **state**

- `hideselection` parameter

  - Hiding a user state selection in the workflow state dialog box is not available in the cloud.
- `hidefrompath` parameter

  - A state cannot be hidden from the progress bar in the workflow state dialog box in the cloud.
- `taskable` parameter

  - Workflow tasks, including manual addition by a user, are not supported in the cloud.
- `changeduedate` parameter

  - By default, the user can edit a state's due date in the cloud.

Other elements not translated include:

- **Read Confirmations** are not translated. In Confluence Cloud, read confirmations must be added by installing and using the [Comala Read Confirmations Cloud app](https://marketplace.atlassian.com/apps/1222969/comala-read-confirmations?hosting=cloud&tab=overview)

The following are translated but have different functionalities in the cloud:

- **Workflow parameters**

  - [Workflow parameters](/cms_trial/space/CDMC/2192837939/Parameters/) can be created and used in the cloud workflow, but have different functionality from those in the server app workflow.
- **Approvals**

  - [Approvals](https://support.appfire.com/space/CDMC/2193195490/Approvals) are available in cloud, but reviewer and assigner settings differ from Data Center. During migration:

    - **Who can review:** Users and groups allowed to review are migrated. Lists containing both users and groups are supported.
    - **Who cannot review:** Users excluded from reviewing, such as the page author, are migrated as excluded reviewers.
    - **Everyone except these people:** Migrated as excluded reviewers. Cloud does not support this configuration as an allow-list.
    - **Who can assign reviewers:** Users and groups allowed to assign reviewers, including configurations that exclude specific users or groups, are migrated.

    User and group names are converted to their cloud equivalents during migration.

    When an approval does not allow reviewer assignment, the migration report warns that copied assigner restrictions are not enforced in cloud.
- **Workflow triggers**

  - [Workflow triggers](/cms_trial/space/CDMC/2192967825/Triggers/) are translated into corresponding workflow events in the cloud, but function differently compared to the hosted app
  - Trigger events without corresponding cloud events are not migrated.
  - If a trigger contains an unsupported condition, the entire trigger is omitted from the translation. If a trigger contains an unsupported action, only that action is omitted.
- **Workflow final state**

  - The [workflow final state](/cms_trial/space/CDMC/2193066115/States/) has a different functionality from the **final** state in the cloud workflow. The **final** state does not add or change restrictions on who can view the **workflow draft version** content or the **workflow approved version** content.
- **Metadata macros used in triggers**

  - Only the **set-metadata macro** is translated into a cloud-compatible JSON workflow. The get-metadata macro is not translated when included in a workflow trigger, but it is available in the cloud as a page macro to display page metadata values on the document.

## Translation of workflow triggers

v7.6.3+

[Workflow triggers](/cms_trial/space/CDMC/2192967825/Triggers/) are available in a cloud workflow, but have different functionality from the hosted app workflow trigger. The **Workflow Translator for Cloud** translates data center workflow triggers based on their events to their corresponding Cloud trigger event.

Some Data Center workflow trigger conditions and actions are not supported in cloud. If a trigger contains an unsupported condition, the entire trigger is omitted from the translation. If a trigger contains an unsupported action, only that action is omitted.

This approach simplifies migration while allowing flexibility for future customization and functionality expansion:

In addition, the workflow visual editor in the Confluence Cloud app now includes an option to add and edit a workflow trigger:

![contentId-2232485018](/cms_trial/assets/3a72e04d-ad8f-4b4f-b68d-fbdc9cc3b556.png)

#### Translation of workflow trigger events

The following workflow trigger events are translated into their equivalent Cloud events to align with the Cloud interface and future functionality:

| **Data Center workflow trigger event** | **Cloud workflow trigger event** | **Data Center release** |
| --- | --- | --- |
| `pageapprovalassigned` | `on-assign` | v7.6.3+ |
| `statechanged` | `on-change-state` | v7.6.3+ |
| `approvalunassigned` | `on-unassign` | v7.6.3+ |
| `pageapproved` or `newsapproved` with `partial=true` | `on-approve` (individual reviewer decision) | v9.2.0+ / v10.2.0+ |
| `pageapproved` or `newsapproved` with `partial=false` or no `partial` condition | `on-approve-completed` (approval completed) | v9.2.0+ / v10.2.0+ |
| `pagerejected` or `newsrejected` with `partial=true` | `on-reject` (individual reviewer decision) | v9.2.0+ / v10.2.0+ |
| `pagerejected` or `newsrejected` with `partial=false` or no `partial` condition | `on-reject-completed` (approval rejected) | v9.2.0+ / v10.2.0+ |
| `stateexpired` | `on-expire` | v7.6.3+ |
| `pageupdated` or `newsupdated` | `on-page-updated` | v9.2.0+ / v10.2.0+ |
| `labeladded` | `on-label-added` | v9.2.0+ / v10.2.0+ |
| `labelremoved` | `on-label-removed` | v9.2.0+ / v10.2.0+ |

**Label event filters**

- - **Label added (**`labeladded`**):** The `label` filter is translated into an `added-label` condition. Multiple labels and negated filters are supported.
  - **Label removed (**`labelremoved`**):** The `label` filter is translated into a `removed-label` condition. Only a single label with the `equals` operator is supported.

Approval triggers also retain their Data Center approval filter. During migration, the `approval` filter is translated into an `approval-name` condition in cloud, so the trigger continues to run only for the specified approval.

In cloud, approval, rejection, and content update events apply to both pages and blog posts.

During migration:

- Equivalent page and blog post triggers are combined into a single trigger.
- Page-only or blog-post-only triggers are migrated with a warning that they also apply to the other content type in cloud.
- Page and blog post triggers for the same event with different conditions or actions are both migrated. The migration report includes a warning about possible duplicate execution.
- When one trigger covers all the cases handled by another trigger with the same actions, only the broader trigger is migrated. The migration report includes a warning about this change.

#### **Translation of workflow trigger conditions**

Cloud supports the `state`, `final`, and `initial` conditions for workflow trigger events. The following table lists the Data Center conditions translated to their cloud equivalents.

| **Data Center workflow trigger condition** | **Cloud workflow trigger condition** | **Notes** | **Data Center release** |
| --- | --- | --- | --- |
| `state` | `state` | Checks the current workflow state. | v7.6.3+ |
| `final` | `final` | Checks whether the current workflow state is a final state. | v7.6.3+ |
| `haslabel` | `has-label` | Checks whether the page has any of the specified labels. Supports multiple labels and negated values. | v9.2.0+ / v10.2.0+ |

Conditions that compare a value against multiple values retain all configured values during migration. The cloud `equals` and `not-equals` operators preserve the Data Center behavior: `=` matches any of the specified values, while `!=` matches none of the specified values.

The Cloud `initial` condition checks whether the workflow is in its initial state. It is not equivalent to the Data Center `initial` condition, which checks the first occurrence of a named state in the workflow.

Data Center trigger conditions without a cloud equivalent are not migrated. If a trigger contains an unsupported condition, the entire trigger is omitted and a migration warning is reported.

#### **Translation of workflow trigger actions**

The following workflow trigger actions are translated into their equivalent Cloud actions to align with the Cloud interface and future functionality:

| **Data Center workflow trigger action** | **Cloud workflow trigger action** | **Notes** | **Data Center release** |
| --- | --- | --- | --- |
| `set-state` | `"change-state"` | Supported parameters:   - `state` parameter is `"state"`   Unsupported parameters:   - `page` | v7.6.3+ |
| `publish-page` | `"publish-page"` | No parameters.  Only used with Comala Publishing app integration. | v7.6.3+ |
| `approve-page` | `"approve"` | Supported parameters:   - `approval` - name of the approval   Unsupported parameters:   - `comment` - `credentials` | v7.6.3+ |
| `reject-page` | `"reject"` | Same as `approve-page`. | v7.6.3+ |
| `set-state-expiry` | `"set-expiration"` | Map `duedate`. | v7.6.3+ |
| `set-message` | `"set-message"` and `"clean-messages"` | Supported parameters:   - `body` - `type`   When the `body` is empty, the cloud action is `"clean-messages"`. | v7.6.3+ |
| `send-email` | `"send-email"` | Map `body` and `subject`; `user` becomes `recipients`. | v7.6.3+ |
| `add-restriction` | `"add-restrictions"` | Limited support; ignore unsupported parameters  The restrictions parameter value is translated with   - user - group - workflow user type parameter - workflow group type parameter   The cloud app restrictions parameter accepts Confluence smart values @watchers, @creator, and @lastUpdatedBy |  |
| `remove-restriction` | `"remove-restrictions"` | Limited support; ignore unsupported parameters  The restrictions parameter value is translated with   - user - group - workflow user type parameter - workflow group type parameter   The cloud app restrictions parameter accepts Confluence smart values @watchers, @creator, and @lastUpdatedBy | v7.6.3+ |
| `set-restrictions` | `"set-restrictions"` | The restrictions parameter value is translated with   - user - group - Confluence smart values - workflow user type parameter - workflow group type parameter   The cloud app restrictions parameter accepts Confluence smart values @watchers, @creator, and @lastUpdatedBy. | 7.6.3+ |
| `set-metadata` | `"set-metadata"` | Supports creating or updating metadata or page parameter values. | v7.9.1+ |
| `set-label` | `"add-labels"` | The boolean `children` parameter is translated and has the same functionality as the hosted app:   - If its value is `true`, the action adds the specified label(s) only to the immediate direct child pages. | v7.7.0+ |
| `remove-label` | `"remove-labels"` | The boolean `children` parameter is translated and has the same functionality as the hosted app:   - If its value is `true`, the action removes the specified label(s) only from the immediate direct child pages.   The cloud app also includes the `clean-labels` trigger action to remove all the labels on a page or blog post. | v7.7.0+ |

Not all of the trigger action parameters are supported in the cloud. The translated workflow template omits these unsupported parameters.

## New workflow trigger actions in the cloud

The following workflow trigger actions are new in the Cloud app and have no equivalent data center workflow trigger action:

- `"assign"` - assign a Confluence user or Confluence user group as a reviewer for an approval
- `"unassign"`- unassign a reviewer from an approval
- `"clear-expiration"` - removes the due date for a state
- `"clean-messages"` - removes any on-screen message notifications (this action is added to a translated workflow when the body of the data center messages action is empty)
- `"clean-labels"` - removes all the labels from a page or from the immediate child pages
- `"copy-page"` - copies the current page as one of a child of the current page, child of a named page, or child of a homepage of a specified space.

As the cloud app has no draft-view restriction (see the [Product comparison](https://appfire.atlassian.net/wiki/spaces/AWPD/pages/617493913) page), after a document has transitioned to the final workflow state, the `"copy-page"` trigger action is useful as a workaround when you want to provide users with view-only access to a copy of the latest approved final state version.

## Related pages

- [Workflow elements and concepts in Comala Document Management Cloud](/cms_trial/space/CDMC/2193066207/Workflow+elements+and+concepts/)
- [Product comparison](https://appfire.atlassian.net/wiki/spaces/AWPD/pages/617493913)