# Milestones & Markers report

The Milestones & Markers report provides a high-level timeline of your portfolio, consolidating critical milestones and key project markers into a single, scannable dashboard. By highlighting major deadlines and phase transitions across your entire roadmap, it gives stakeholders and leadership immediate visibility into upcoming deliverables and overall schedule health.

![milestones-markets.png](/cms_trial/assets/0093dda6-d7df-49a1-8ece-70a4b29e00f7.png)

You can create a Milestones & Markers report in a Portfolio box to track multiple projects. Or create it in the main project box to track a single project.

## What does the report show?

The report shows:

- Current and future milestone and marker information.
- Past information on milestones that are not moved to **Done** status.

The report does not show:

- Past markers.
- Past milestones moved to **Done**.

| **Element** | **Description** |
| --- | --- |
| Name | Name of the element |
| End date | Current end date of the element |
| Baseline | Deviation from the baseline:   - If a baseline hasn't been created, the field remains empty - If a baseline exists, the app calculates the difference (number of days) between the baseline end date and the current end date Dates highlighted in Milestones panel   - 0d → task on schedule (baseline date = end date) Green milestone   - -Xd → task behind schedule (baseline date < end date) Red milestone   - +Xd → task ahead of schedule (baseline date > end date) Purple milestone |
| Source | box the item was created in. |

- The Today marker is always visible.

  ![Today milestone](/cms_trial/assets/b1412fcb-d542-4095-99ad-168bbcd8c0ee.png)
- The milestone color corresponds to their setup in the Gantt module.

  ![marker-first-row.png](/cms_trial/assets/bbde3f51-881e-49f6-8bfc-72d7c3e1f628.png)![Markers, Stage II](/cms_trial/assets/b07b1bb0-aac7-4dcc-8f1c-39e3ecdc135c.png)
- color of markers corresponds to their setup

  ![progress-check-a.png](/cms_trial/assets/0508b8ea-dec4-46d7-b6ef-d42d19d7f443.png)

### Markers

Inheritance from upper levels:

- Markers from lower-level boxes are not visible.
- Markers from upper-level boxes are visible.

In the Source column, you can see what box a marker is from. Markers from upper-level boxes are included in the report.

![Supplementary Program](/cms_trial/assets/3dfebbe4-c5ca-477a-9e64-ef01a6cb740f.png)![supplementary-program-ii.png](/cms_trial/assets/7d18d09a-d91e-4e2c-9158-59a89762fa2e.png)

Markers from lower-level boxes are not included.

![markers-from-lower-level.png](/cms_trial/assets/4ecd88ac-af54-4ce6-a9bb-2141db0cf79b.png)

### Milestones

Inheritance from lower levels:

- Milestones from lower-level boxes are visible
- Markers from upper-level boxes are not visible.

In the Source column, you can see what box a milestone is from. Milestones from lower-level boxes are included in the report.

![Comparing views of milestones](/cms_trial/assets/dc368c77-dd3c-4dd5-a0a2-a792cba9c23e.png)![program-a-cross.png](/cms_trial/assets/52826384-9eb8-44bc-86fe-f4a4f649d0fc.png)

Milestones from upper levels are not included.

![milestones-from-upper-level.png](/cms_trial/assets/6ebb8d44-cfc2-491e-b9ce-70984582fbd6.png)

## Report configuration

Report configuration/ edit/ delete information can be found on [Report configuration](/cms_trial/space/SPM/1918766118/Report+configuration/). Report management works the same for all reports.

### Available fields

![Milestones and Markers window, Show milestones and markers option](/cms_trial/assets/bca1a831-64bf-4404-acc1-0c0ae3552821.png)

| **Element** | **Description** |
| --- | --- |
| **Name** | The report name is displayed in the header of each report. |
| **Content** | You can select one of the three options:   - Show milestones and markers - Show milestones only - Show markers only |