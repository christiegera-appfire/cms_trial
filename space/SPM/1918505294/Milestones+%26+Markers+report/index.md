# Milestones & Markers report

The Milestones & Markers report provides a high-level timeline of your portfolio, consolidating critical milestones and key project markers into a single, scannable dashboard. By highlighting major deadlines and phase transitions across your entire roadmap, it gives stakeholders and leadership immediate visibility into upcoming deliverables and overall schedule health.

Image — asset pipeline pending  
milestones-markets.png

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
| Baseline | Deviation from the baseline:   - If a baseline hasn't been created, the field remains empty - If a baseline exists, the app calculates the difference (number of days) between the baseline end date and the current end date  Image — asset pipeline pending Dates highlighted in Milestones panel    - 0d → task on schedule (baseline date = end date)  Image — asset pipeline pending Green milestone   - -Xd → task behind schedule (baseline date < end date)  Image — asset pipeline pending Red milestone   - +Xd → task ahead of schedule (baseline date > end date)  Image — asset pipeline pending Purple milestone |
| Source | box the item was created in. |

- The Today marker is always visible.

  Image — asset pipeline pending  
  Today milestone
- The milestone color corresponds to their setup in the Gantt module.

  Image — asset pipeline pending  
  marker-first-row.png

  Image — asset pipeline pending  
  Markers, Stage II
- color of markers corresponds to their setup

  Image — asset pipeline pending  
  progress-check-a.png

### Markers

Inheritance from upper levels:

- Markers from lower-level boxes are not visible.
- Markers from upper-level boxes are visible.

In the Source column, you can see what box a marker is from. Markers from upper-level boxes are included in the report.

Image — asset pipeline pending  
Supplementary Program

Image — asset pipeline pending  
supplementary-program-ii.png

Markers from lower-level boxes are not included.

Image — asset pipeline pending  
markers-from-lower-level.png

### Milestones

Inheritance from lower levels:

- Milestones from lower-level boxes are visible
- Markers from upper-level boxes are not visible.

In the Source column, you can see what box a milestone is from. Milestones from lower-level boxes are included in the report.

Image — asset pipeline pending  
Comparing views of milestones

Image — asset pipeline pending  
program-a-cross.png

Milestones from upper levels are not included.

Image — asset pipeline pending  
milestones-from-upper-level.png

## Report configuration

Report configuration/ edit/ delete information can be found on [Report configuration](/cms_trial/space/SPM/1918766118/Report+configuration/). Report management works the same for all reports.

### Available fields

Image — asset pipeline pending  
Milestones and Markers window, Show milestones and markers option

| **Element** | **Description** |
| --- | --- |
| **Name** | The report name is displayed in the header of each report. |
| **Content** | You can select one of the three options:   - Show milestones and markers - Show milestones only - Show markers only |