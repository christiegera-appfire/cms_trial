# copy-page

## Overview

The **Copy Page** workflow trigger action automatically copies a Confluence page to one or more destinations when a specified workflow event occurs.

You can configure up to five target locations, specify the target page title and publisher, and select the page elements to copy.

You can also copy the workflow state, metadata, and Document Activity as read-only information on the target page. This preserves the document control information from the source page at the time of copying.

## Why use the Copy Page action?

Use the Copy Page action to keep working drafts separate from approved content.

For example, when a policy reaches the *Approved* workflow state, the action automatically copies it to a separate space. Authors can continue editing the source page without affecting the approved copy.

For a step-by-step example, see [Separate draft and approved content with the Copy Page action](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=cdmc&title=Separate%20draft%20and%20approved%20content%20with%20the%20Copy%20Page%20action&linkCreation=true&fromPageId=2193950590).

## Before you begin

Before configuring the Copy Page action:

- Ensure the source page has a Comala Document Management workflow applied.
- Identify the destination space or parent page where you want to copy the content.
- Ensure the selected publisher has permission to create and edit pages at the destination and isn't prevented by page restrictions.

If the selected publisher doesn't have the required permissions, Comala Document Management retries the copy using the app user. If this attempt also fails, the page isn't copied.

## Configure the Copy Page action

Add the **Copy Page** action to a workflow trigger to automatically copy a page when a specified event occurs and its conditions are met.

To configure the action:

1. Log in to your Confluence space. Go to **Space Apps >** **Comala Document Management**.
2. Open an existing workflow or create a new one in the workflow builder.
3. In the *Navigator* panel, click to add a new trigger or edit an existing trigger.
4. Select the trigger event and configure any required conditions.   
   For example, to copy a page when it reaches the *Approved* workflow state, select **State changed** as the trigger event and add the condition **State** **equals** *Approved*.

   ![image-20261119-130315.png](/cms_trial/assets/d735f1b0-aec7-467a-9bdc-aa9f9a92a754.png)
5. Under **Actions**, click **Add action**.
6. Select **Copy Page** from the **Action** dropdown menu.

   ![image-20261119-130529.png](/cms_trial/assets/b7e751e2-129c-4e95-a034-d967e73b2853.png)
7. Configure the **Copy Page** *Action Parameters*:

- **Target space:** Select the destination space where you want to copy the page. This field is required.
- **Parent page location:** Choose where to place the copied page within the selected target space:

  - **Child of current page:** Copies the page as a child of the source page.
  - **Child of home page (default):** Copies the page as a child of the target space's home page.
  - **Select specific page:** Copies the page as a child of a selected parent page. When you select this option, use the required **Parent page** field to choose the destination parent page.![image-20261119-125510.png](/cms_trial/assets/32290ea9-6ba1-4a08-a076-9979900e740c.png)
- **Add target location (optional):** Click **Add target location** to copy the page to additional destinations. You can configure up to five target locations in a single **Copy Page** action.

  For each additional destination, select the **Target space** and **Parent page location**.

  To remove a destination, click the **X** icon next to the target location.

![image-20261119-131108.png](/cms_trial/assets/0040e55e-253d-4b74-948f-95d515454895.png)

When copying a page to a different space, **Mirror source page** option replaces **Child of current page**. This option mirrors the source page's hierarchy in the target space.

![image-20261119-165404.png](/cms_trial/assets/47a5680d-7806-430a-aa99-c4882e742b65.png)

- **Target page title:** Select how to name the copied page:

- - **Keep same title (default):** Uses the source page title.
  - **Custom title:** Creates a title using the value entered in the **Title template**.
  - **Add prefix:** Adds the value entered in the **Title template** before the source page title.
  - **Add suffix:** Adds the value entered in the **Title template** after the source page title.

    ![image-20261119-131301.png](/cms_trial/assets/f5404ac5-3abf-4ce5-b5b8-c142022132cf.png)
- **Title template:** When you select *Custom title*, *Add prefix*, or *Add suffix*, enter the required text in the **Title template**. You can use text or value references, such as `@content.title@`, to generate the target page title dynamically. For example, if the source page is named *Remote Work Policy*, selecting *Add prefix* and entering `Approved -` creates a target page titled *Approved - Remote Work Policy*.

![image-20261119-131643.png](/cms_trial/assets/abf8de32-e57d-49c3-bcc4-820b0bc27a56.png)

For more information about supported value references, see [Variables](/cms_trial/space/CDMC/3842114162/Variables/).

- **Target page publisher:** Select the user or app identity that performs the copy operation:

  - **Comala Document Management (default):** Uses the Comala Document Management app user.
  - **Triggering user:** Uses the user who triggered the workflow event.
  - **Original page creator:** Uses the user who created the source page.
  - **Original page owner:** Uses the owner of the source page.
  - **Last person who edited:** Uses the most recent editor of the source page.

    ![image-20261119-131549.png](/cms_trial/assets/d8079d30-a71f-4c4a-b257-9bbbdf058357.png)

The selected publisher must have permission to create and edit pages in the destination space.

To keep approved content separate from working drafts, we recommend selecting **Comala Document Management** as the publisher. This allows the app user to copy pages without requiring individual users to have create or edit permissions in the destination space.

If the selected publisher doesn't have the required permissions, the action uses the app user to retry the copy. If neither has the required permissions, the page isn't copied.

The user who creates the target page becomes its owner. If the publisher changes during subsequent copy operations, the target page retains its original owner, and the new publisher is listed as a contributor.

- **Confluence content:** Select the additional page elements to include in the copy:

  - **Attachments:** Copies files attached to the source page.
  - **Labels:** Copies the source page's Confluence labels.
  - **Page properties:** Copies the Confluence content properties associated with the source page.
  - **Custom content:** Copies custom content associated with the source page.
  - **Restrictions:** Copies the source page's view and edit restrictions.

All five options are selected by default. Clear the checkbox for any element you don't want to copy.

![image-20261119-131926.png](/cms_trial/assets/2fa13b44-ec64-41a9-8156-9ec1c39ece61.png)

- **Comala Document Management data:** Under **Data to copy**, select the workflow information to include on the target page:

  - **No Comala Document Management data (default):** Copies the page without its workflow state, metadata, or Document Activity. Workflows configured in the destination space apply as usual.
  - **Full Comala Document Management data:** Copies the workflow state, metadata, and Document Activity as read-only information. The target page becomes a frozen page, and workflows configured in the destination space don't apply.

    ![image-20261120-131147.png](/cms_trial/assets/85bb2f89-e175-4099-acf9-a3fb99c736e3.png)

When you select **Full Comala Document Management data**, the target page retains the workflow information from the source page at the time of copying.

On a frozen page:

- The **Workflow State** dialog displays the copied workflow state and provides access to Document Activity.
- Workflow transitions and approvals aren't available.
- The copied workflow information is updated the next time the Copy Page action updates the target page.

Freezing workflow information doesn't prevent users from editing the page content in Confluence. To prevent unintended changes, restrict editing permissions in the destination space.

For more information, see [Behavior and known limitations](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=cdmc&title=Behavior%20and%20known%20limitations&linkCreation=true&fromPageId=2193950590).

1. Click **Apply** to save the action.

   ![image-20261120-133857.png](/cms_trial/assets/06dce996-dd6d-40a3-b291-802195bbf088.png)

1. **Save** the trigger and workflow.

The Copy Page action runs when the configured trigger event occurs, and its conditions are met.

### Document Activity

When the Copy Page action successfully copies a page, an entry is added to the source page's Document Activity for each destination. Each entry includes a link to the corresponding target page.

![image-20261201-135551.png](/cms_trial/assets/402c7606-8c5f-4f21-96a0-44e92bc65668.png)

## `copy-page` JSON code

When you add a **Copy Page** action using the workflow builder's visual editor, the corresponding `copy-page` action is automatically added to the workflow JSON in the code editor.

You can also use the code editor to configure the `copy-page` action directly.

![image-20261120-133343.png](/cms_trial/assets/18d50dad-d92d-4924-be4f-8dd75a411abe.png)

### `copy-page` parameters

The following parameters define the destination, page title, publisher, and content included in the copy.

| **Parameter** | **Description** | **Example value** |
| --- | --- | --- |
| `action` | Identifies the trigger action. | `copy-page` |
| `target-locations` | Defines the destinations for the copied page. Supports up to five target locations. | Array of target locations |
| `spaceKey` | Specifies the destination space using its Confluence space key. | `MCH` |
| `parent-location` | Specifies where the copied page is placed within the destination space. | `space-home` |
| `title-strategy` | Specifies how the target page title is generated. | `suffix` |
| `title` | Specifies the title template used with the selected title strategy. | `(@date@)` |
| `publisher-strategy` | Specifies the user or app identity that performs the copy operation. | `cdm_app_user` |
| `copy-properties` | Determines whether Confluence content properties are copied to the target page. | `true` |
| `copy-restrictions` | Determines whether page-level restrictions are copied to the target page. | `true` |
| `copy-attachments` | Determines whether attachments are copied to the target page. | `true` |
| `copy-labels` | Determines whether Confluence labels are copied to the target page. | `true` |
| `copy-custom-content` | Determines whether custom content is copied to the target page. | `true` |
| `copy-cdm-data` | Determines whether workflow state, metadata, and Document Activity are copied as read-only information. When set to `true`, the target page becomes a frozen page. | `true` |

The five Confluence content-copying options are enabled by default in the visual editor. Set the corresponding parameter to `false` to exclude that content from the copy.

### Trigger code example

The following example copies a page to two destination spaces when its workflow state changes to *Approved*.

```json
"triggers": [
  {
    "event": "on-change-state",
    "conditions": [
      {
        "state": {
          "operator": "equals",
          "value": [
            "Approved"
          ]
        }
      }
    ],
    "actions": [
      {
        "action": "copy-page",
        "title-strategy": "suffix",
        "publisher-strategy": "cdm_app_user",
        "copy-attachments": true,
        "copy-labels": true,
        "copy-properties": true,
        "copy-restrictions": true,
        "copy-custom-content": true,
        "copy-cdm-data": true,
        "target-locations": [
          {
            "parent-location": "space-home",
            "spaceKey": "MCB"
          },
          {
            "parent-location": "space-home",
            "spaceKey": "TARGETSPACE"
          }
        ],
        "title": "(@date@)"
      }
    ]
  }
]
```

This trigger runs when the workflow state changes to *Approved* and copies the page to two destination spaces (`MCB` and `TARGETSPACE`).

- The copied pages are placed under each destination space's home page.
- The target page title includes a date-based suffix.
- The Comala Document Management app user performs the copy.
- Attachments, labels, content properties, restrictions, and custom content are copied.
- Workflow state, metadata, and Document Activity are copied as read-only information, creating a frozen page at each destination.

### Required configuration

The `copy-page` action requires the following configuration:

- `target-locations` - Defines where the page is copied. At least one target location must be configured, with a valid `spaceKey` identifying the destination space.
- `title-strategy` - Determines how the copied page is named. The default option is **Keep same title**.
- `publisher-strategy` - Determines which user or app identity performs the copy operation. The default option is **Comala Document Management**.
- `copy-cdm-data` - Determines whether CDM state, metadata, and Document Activity are included in the copied page. The default selection in the workflow builder is **No Comala Document Management data**.

The destination space must exist, and the publisher must have the required permissions to create and edit pages at the destination.

## Restrictions and limitations

- The Copy Page action doesn't support space home pages, blog posts, or live pages.
- Copying pages with many or large attachments may time out.
- Subsequent copy operations update the existing target page instead of creating another copy.
- Users with edit permissions can modify target pages directly in Confluence. Changes to labels or attachments aren't detected.

To keep copied content consistent with the approved version, restrict editing permissions in the destination space and make changes to the source page.

For more information, see [Behavior and known limitations](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=cdmc&title=Behavior%20and%20known%20limitations&linkCreation=true&fromPageId=2193950590).

## Related pages

- [Separate draft and approved content with the Copy Page action](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=cdmc&title=Separate%20draft%20and%20approved%20content%20with%20the%20Copy%20Page%20action&linkCreation=true&fromPageId=2193950590)
- [Copy Page vs. Comala Publishing](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=cdmc&title=Copy%20Page%20vs.%20Comala%20Publishing&linkCreation=true&fromPageId=2193950590)
- [Behavior and known limitations](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=cdmc&title=Behavior%20and%20known%20limitations&linkCreation=true&fromPageId=2193950590)