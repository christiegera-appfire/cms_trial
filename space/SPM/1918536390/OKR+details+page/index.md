# OKR details page

**About this page**

This page describes features that are supported **only** in [**BigPicture Advanced**](/cms_trial/space/SPM/3451617346/BigPicture+Standard+vs+Advanced/). These features are not available in BigPicture Standard.

The OKR details page displays data for the Strategic theme, Objective, or Key Result, depending on which item you are viewing. On the OKR details page, you can:

- Carry out all actions throughout the [OKR lifecycle](/cms_trial/space/SPM/1918863610/OKR+lifecycle+and+management/) (such as create, close, delete, link, and more).
- Launch the [Strategic Area](/cms_trial/space/SPM/2325217590/Strategic+Areas/) (only on the Strategic theme details page).
- [Restrict OKR](/cms_trial/space/SPM/1918864985/OKR+restrictions+(per+OKR)/)

- The scope of your actions on this page depends on your role or granted permissions.
- Visit the [Edit OKRs](/cms_trial/space/SPM/1918669695/Edit+OKR/) page to learn more about editing details on the *OKR Details* page.

Below, you can watch a short video overview.

## Access the OKR details page

You can access the *OKR details* page through the:

### OKR details side panel

1. On the **OKR details side panel**, click the **More actions** (**…**) button.
2. Select **Details** from the dropdown.

![OKR details side panel. The additional menu is opened.](/cms_trial/assets/aa996847-a8c5-4b76-9c37-56185f540ad0.png)

### OKR key link

Similar to the Jira work item key link, the OKR key link is unique and opens the details page for the selected OKR.

![OKR key link on the progress dashboard page.](/cms_trial/assets/2cee3587-bda3-48c8-a1fe-307df418e060.png)

## OKR details page

Below, you can find a quick guide through the main sections and tabs, helping you understand how to use them to stay on top of your goals.

![OKR Details page (Progress tab).](/cms_trial/assets/235811be-5169-4b03-9313-7f576c9da25e.png)

### OKR key, status, name, and description

![OKR details page showing the breadcrumb navigation, OKR name, description, and management controls.](/cms_trial/assets/90fe5069-07da-4661-b911-38fa77931c5b.png)

#### 1. Breadcrumbs

Use the breadcrumbs section to:

- View the current OKR hierarchy.
- Navigate back to the *Overview* page.
- Add or update the parent OKR.

#### 2. OKR name and description

View and edit the OKR name and description inline. You cannot change the name and description of a closed OKR.

#### 3. Manage OKR

The buttons let you perform actions related to the OKR you're currently viewing.

- Update progress for manual OKRs and the status of auto/manual OKRs.
- Restrict the OKR.
- Launch [Strategic Areas](/cms_trial/space/SPM/2325217590/Strategic+Areas/) (Strategic themes only).
- Convert, close, clone, and delete the selected OKR.
- Clear update history.

### Details

The **Details** section displays all [OKR attributes](/cms_trial/space/SPM/2324726185/OKR+attributes/) for the selected OKR, including [custom fields](/cms_trial/space/SPM/3247341685/OKR+custom+fields/).

You can edit all fields inline except **Last updated**. If the item you are viewing is a Strategic theme, you cannot edit its **Type**.

![Details section on the OKR details page.](/cms_trial/assets/f5a4a5a6-6dc0-478b-85ca-25abe640bc5d.png)

### Progress (tab)

The *Progress* tab displays details about the selected OKR and its progress.

![Progress chart, milestones, and the activity section on the OKR details page.](/cms_trial/assets/795de7a5-01ce-4ebe-8fca-d8f5787aa918.png)

#### 1. Progress chart

The progress line chart visualizes the actual OKR progress and calculated expected progress based on the elapsed period. It also maps OKR milestones on the timeline.

#### 2. Child statuses/ KR values

If you are viewing a Strategic theme or Objective, the chart displays status tags you can click to filter and view child items with that specific status (a list opens in the *Child OKRs* tab). If a Strategic theme or Objective is in manual mode, it displays the mode type instead.

If the OKR you are viewing is a Key Result, the chart displays Start, Current, and Target values.

![Key Result values on the progress chart.](/cms_trial/assets/265286b0-fcf7-4d84-a34b-241d160d5d98.png)

#### 3. Milestones

The **Milestones** section tracks OKR milestones.

In this section, you can:

- Add, edit, and delete milestones.
- Review the health of milestones.
- Filter milestones by the **Upcoming**, **Achieved**, and **Missed** statuses.
- Sort milestones by **Due date**, **Name**, or **Status**.

Learn more about [OKR milestones](/cms_trial/space/SPM/3667657103/OKR+milestones/).

#### 4. Activity

The **Activity** section tracks all manual and automated status and progress updates for your OKRs. It displays a chronological changelog whenever a user updates an OKR field, modifies linked boxes and work items, or posts a progress update.

Note that when a Key Result (KR) progress is updated, the parent OKR's progress will also update automatically if it is set to auto-progress tracking (automatic updates are logged by the **OKRobot**).

In this section, you can:

- View and add updates.
- View and leave comments.
- Filter activities by **All updates** and **Manual updates**. See [Update OKR](/cms_trial/space/SPM/1918637972/Update+OKR/) for more information.
- Pin activities.
- Edit and delete activities.
- Sort activities A-Z/Z-A.

![OKR Activity section on the OKR details page.](/cms_trial/assets/0ef50fde-c7cc-4b9b-854e-9eb4ebf0e94b.png)

### Child OKRs (tab)

The *Child OKRs* tab is available only for Strategic themes and Objectives. It displays all direct child items for the selected OKR.

![Child OKRs tab.](/cms_trial/assets/ce1cc7b5-8569-4f15-b90b-ea1adf5199bd.png)

In this tab, you can:

- Review key details of child OKRs.
- Filter the list of child OKRs by the status and OKR type.
- Hide [closed OKRs](/cms_trial/space/SPM/1918800058/Close+OKR/).
- Add a new OKR.

### Linked work (tab)

The *Linked work* tab displays all work items and boxes connected directly to the Key Result (KR). For Strategic Themes or Objectives, the tab aggregates all work items linked to their child KRs.

![The Linked Work tab.](/cms_trial/assets/2e9460cc-2f4f-43d0-8ac3-3825ca688320.png)

#### 1. Jira work items

The **Jira work items** section lists up to 50 Jira work items associated with this OKR, including those linked directly or aggregated through child KRs.

In this section, you can:

- Review the status and progress of the linked Jira work items without switching to Jira or other BigPicture modules.
- Click the Jira key to view the full work item details in Jira.
- Filter linked work items by their Jira status category (**To do**, **In progress**, and **Done**).
- Sort linked work items (A-Z/ Z-A).
- [Link and unlink work items](/cms_trial/space/SPM/1918507296/Link+work+items+to+Key+Results/) (only at the KR level).
- Refresh the list.

#### 2. BigPicture boxes

The **BigPicture boxes** section lists all boxes associated with this OKR, including those linked directly or aggregated through child KRs.

In this section, you can:

- Review the status and progress of the linked boxes without switching to other BigPicture modules.
- Click the BigPicture key to open a box in the default module.
- Filter linked boxes by their [box status](/cms_trial/space/SPM/1918829911/Box+lifecycle/) (**To do**, **In progress**, and **Done**).
- Sort linked boxes (A-Z/ Z-A).
- [Link and unlink boxes](/cms_trial/space/SPM/2229665803/Link+boxes+to+Key+Results/) (only at the KR level).
- Refresh the list.

#### 3. External links

The **External links** section lists links to external sources relevant to the current OKR, such as strategic plans, designs, and spreadsheets.

In this section, you can:

- Add, edit, open, and delete links.
- Refresh the list.

### Linked OKRs (tab)

The *Linked OKRs* tab lists OKR dependencies, contributions, and copies of the OKR you're currently viewing.

- Dependency and contribution links do not affect OKR progress.
- Dependencies and contributions created between two OKRs can be viewed and tracked on the [*Dependencies*](/cms_trial/space/SPM/3850666100/OKR+Dependencies/) page.

![The Linked OKRs tab.](/cms_trial/assets/90c3eaa6-0c16-4391-bd33-3dc2ebcf0e44.png)

#### 1. Dependencies

The **Dependencies** section lists all OKRs linked to the current one via a dependency link. This section also shows the status, progress, and owner of each linked OKR.

There are two types of dependency links:

- **blocks** -OKR A blocks OKR B's progress.
- **blocked by** - OKR A's progress is blocked by OKR B.

Dependency links are bi-directional, meaning adding a link from OKR A to OKR B also creates a link from OKR B to OKR A. You can add dependencies between cloned OKRs and OKRs in a different box.

In this section, you can:

- Add and remove dependency links.
- Sort listed OKRs.

#### 2. Contributions

The **Contributions** section lists all OKRs that contribute to—or receive contributions from—the OKR you are currently viewing.

There are two types of contribution links:

- **supports** - OKR A contributes to OKR B's progress.
- **supported by** - OKR B supports OKR A's progress.

Contribution links are bi-directional and show OKRs that support each other, even if they are not in a direct hierarchy or even in the same box. Each child OKR automatically contributes to its direct OKR parent.

In this section, you can:

- Add and remove contribution links.
- Sort listed OKRs.

#### 3. Copies

View the copies [(clones) of the OKR](/cms_trial/space/SPM/1918864386/Clone+OKR/) you are currently viewing.