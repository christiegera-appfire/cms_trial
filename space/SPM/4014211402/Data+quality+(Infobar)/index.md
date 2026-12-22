# Data quality (Infobar)

Maintaining high schedule integrity across complex roadmaps is critical for executive reporting and predictability. The Data Quality scanner, embedded in your planning view, automatically audits your Gantt schedule against established governance standards and catches scheduling conflicts, broken dependencies, and incomplete metadata before they derail delivery.

The scanner in the Data Quality tab can help you:

- Identify misaligned dependencies and overdue items early, preventing cascading delays across sprints and Program Increments (PIs).
- Ensure parent-child relationships and sprint timelines reflect actual execution status, preventing false progress indicators.

The data quality scanner can also check your OKRs. To include them, enable the Objectives & Key Results [automatic structure builder](/cms_trial/space/SPM/1918536846/Automatic+task+structure+(structure+builders)/) so that OKRs appear in the Gantt module's task tree.

## Access

To inspect all active tasks against built-in rules, go to the **Gantt module** > **Infobar** > **Data quality tab** and click the **Run data quality scan** button.

Image — asset pipeline pending  
Data quality tab in the Gantt module.

## Scanning rules

The scanner checks your scheduled tasks against the following rules across three core categories: Plan completeness, Delivery risk, and Status/Progress consistency. Each category group can be collapsed and expanded.

Visit the [Data quality rules](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=spm&title=Data%20quality%20rules&linkCreation=true&fromPageId=4014211402) page to read the definition behind each rule.

#### Plan completeness

Verifies resource allocation and missing task dates.

Image — asset pipeline pending  
Plan completeness scan results.

#### Delivery risk

Identifies sequence bottlenecks, expired milestones, and unmanaged scope carryover.

Image — asset pipeline pending  
Delivery risk data scan results.

#### Status/Progress consistency

Ensures lifecycle states, resolution fields, and timeline dates remain logically synchronized across parent and child items.

Image — asset pipeline pending  
Status and progress consustency data scan results.

## Snipe to task

Click the **Snipe to task** button next to the task in the Data Quality tab to highlight it on the task tree and on the Gatt timeline.

Image — asset pipeline pending  
Snipe to task option.

Now, you can inspect the task causing the violation and fix the invalid data.

## Ignore warnings

You can ignore individual warnings by marking them with the **Ignore warnings** status.

Image — asset pipeline pending  
Ignore warnings icon.

Hover over the cell next to the task and click the **Ignore warning** icon when it appears.

Ignored warnings are hidden from the data scan results. To view them again, turn on the **Show ignored warnings** toggle. To restore a warning, click the icon again to remove its ignored status.