# Data quality (Infobar)

Maintaining high schedule integrity across complex roadmaps is critical for executive reporting and predictability. The Data Quality scanner, embedded in your planning view, automatically audits your Gantt schedule against established governance standards and catches scheduling conflicts, broken dependencies, and incomplete metadata before they derail delivery.

The scanner in the Data Quality tab can help you:

- Identify misaligned dependencies and overdue items early, preventing cascading delays across sprints and Program Increments (PIs).
- Ensure parent-child relationships and sprint timelines reflect actual execution status, preventing false progress indicators.

The data quality scanner can also check your OKRs. To include them, enable the Objectives & Key Results [automatic structure builder](/cms_trial/space/SPM/1918536846/Automatic+task+structure+(structure+builders)/) so that OKRs appear in the Gantt module's task tree.

## Access

To inspect all active tasks against built-in rules, go to the **Gantt module** > **Infobar** > **Data quality tab** and click the **Run data quality scan** button.

![Data quality tab in the Gantt module.](/cms_trial/assets/b608f2af-fea6-4d84-9d55-91225a89595c.png)

## Scanning rules

The scanner checks your scheduled tasks against the following rules across three core categories: Plan completeness, Delivery risk, and Status/Progress consistency. Each category group can be collapsed and expanded.

Visit the [Data quality rules](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=spm&title=Data%20quality%20rules&linkCreation=true&fromPageId=4014211402) page to read the definition behind each rule.

#### Plan completeness

Verifies resource allocation and missing task dates.

![Plan completeness scan results.](/cms_trial/assets/bc6157ae-d321-48dd-a85b-77ba7af35d32.png)

#### Delivery risk

Identifies sequence bottlenecks, expired milestones, and unmanaged scope carryover.

![Delivery risk data scan results.](/cms_trial/assets/4ac32907-f0b8-404d-91b7-97262363fdf3.png)

#### Status/Progress consistency

Ensures lifecycle states, resolution fields, and timeline dates remain logically synchronized across parent and child items.

![Status and progress consustency data scan results.](/cms_trial/assets/29d4c57a-387f-4494-a5a9-9c4d4daa88e6.png)

## Snipe to task

Click the **Snipe to task** button next to the task in the Data Quality tab to highlight it on the task tree and on the Gatt timeline.

![Snipe to task option.](/cms_trial/assets/6d767674-5036-49a1-98dd-d90bb93742df.png)

Now, you can inspect the task causing the violation and fix the invalid data.

## Ignore warnings

You can ignore individual warnings by marking them with the **Ignore warnings** status.

![Ignore warnings icon.](/cms_trial/assets/b8977522-8cae-42c0-9ec0-8d0743452051.png)

Hover over the cell next to the task and click the **Ignore warning** icon when it appears.

Ignored warnings are hidden from the data scan results. To view them again, turn on the **Show ignored warnings** toggle. To restore a warning, click the icon again to remove its ignored status.