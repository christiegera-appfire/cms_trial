# Velocity report

The Velocity report measures your team's historical delivery rate by tracking the amount of work completed in each iteration. By comparing planned scope with actual delivery across past sprints, it gives product owners and project managers reliable forecasting data to plan future iterations with confidence.

Image — asset pipeline pending  
story-point-chart.png

## What does the report show?

The Velocity chart shows the velocity value as a trend line. The report shows the average value calculated for a selected sprint. The velocity value calculated for the last sprint is additionally displayed at the end of the chart.

**The report is based on story points**.

- Grey column - team capacity in a given period
- Green column - story points of done tasks

The data breakdown is based on the program structure (box structure). The velocity report shows two columns for each sub-box (such as Iteration).

This report is generated per team.

### Grey column (team capacity)

**Planned value** (grey column) **= capacity of a team per sub-box time period**

The planned value comes from the Capacity Planning tab in the Resources module. This value is always initially calculated based on the availability of team resources in a given period but can be manually overridden in the capacity planning tab of the Board module.

Image — asset pipeline pending  
safe-team-alfa-2.png

Image — asset pipeline pending  
safe-chart-compare.png

How to check if the values were manually changed?

Go to the **Board module > Capacity Planning** tab **> Highlight changes.** Manually adjusted values will be indicated in orange.

Image — asset pipeline pending  
Capacity planning in the Board module. The Highlight changes option is enabled.

If the value was not manually overridden → **Planned** value (grey column) **=** **Team capacity per day** (*sum of individual capacities of team members per day*)\* **box duration** (such as an Iteration).

For example:

- Daily capacity of Team Alfa = 3 points
- Iteration 1.2 = 11 workdays

In such a case, the Planned capacity for Iteration 1.2 = 11x3 = 33 story points

Image — asset pipeline pending  
velocity-compare.png

### Green column (a sum of completed tasks)

Only tasks in **Done** status are included in the calculation as shown in the screenshot.

Image — asset pipeline pending  
safe-art-compare-2.png

Iteration 1.1 contains four done tasks assigned to Team Alfa.

Story points sum = 5 + 3 + 2 + 6 = 16

Image — asset pipeline pending  
storypoint-sum.png

## Scope of the report

When you create a Velocity report:

- Information is broken down to the lowest available box level
- A report is created in a current box, and only sub-boxes nested under that box are included in the velocity calculation.
- All boxes in the report are on the same hierarchical level.

#### **Case 1 - Report created in the main program box**

| **Report created in "SAFe ART (Smart house)"** | **Result** |
| --- | --- |
| **Lowest available level** | **Iteration** (2nd level under the main program box) |
| **Included boxes** | **All Iterations** (all are nested under the main program box) |
| **All on the same level** | All Iterations are on the same level in the box hierarchy (2nd level under the main program box) |

Image — asset pipeline pending  
case-2-report.png

Resulting velocty report:

Image — asset pipeline pending  
case-2-resulting-report.png

#### Case 2 - Report created in a Program Increment

| **Report created in "Program Increment 1"** | **Result** |
| --- | --- |
| **Lowest available level** | **Iteration** (2nd level under the main program Bbox) |
| **Included boxes** | **3 Iterations** (nested under Program Increment 1 - Iterations nested under other Program Increments are not included) |
| **All on the same level** | All Iterations are on the same level in the box hierarchy (2nd level under the main program box) |

Image — asset pipeline pending  
case-2-resulting-reports.png

Resulting report:

Image — asset pipeline pending  
case-2-resulting-reports-2.png

## Report configuration

Visit the [Report configuration](/cms_trial/space/SPM/1918766118/Report+configuration/) page to learn how to create and manage reports.

### Available fields

You can customize the following report fields:

Image — asset pipeline pending  
velocity-report-configuration-2.png

| **Element** | **Description** |
| --- | --- |
| **Name** | The report name is displayed in the header of each report. |
| **Show iterations with empty capacity** | When selected, boxes with team capacity = 0 are included in the report  Image — asset pipeline pending team-capacity.png  When team capacity = 0?   - team memberships of all members have ended - individuals in the team have no capacity (for example, if everyone has time off, team capacity = 0) |
| **Show the velocity line on the chart** | checkbox, checked by default |
| **The number of iterations used to calculate velocity** | numeric field, integers only, from 1 to 9, default value = 3 |
| **Project**(conditional field) | This field is available in Portfolio boxes (more information below). If a Velocity report is added to a Portfolio box containing multiple projects, you will need to specify which project the report should be generated for.  Image — asset pipeline pending velocity-report-project-highlight.png |
| **Team** | The report is generated for the selected team. |

## Conditions

- Tasks must be assigned to teams
- Tasks must have a story points value
- Lower-level sub-boxes must exist (otherwise, the report will be empty)
- Lower-level sub-boxes must have their scope type set to sub-scope (in most cases, those will be Program Increments and Iterations).

### Tasks without a team

Tasks not assigned to a team are not included in the calculation (ignored).

### Sub-scope boxes

The report is based on lower-level boxes. Their scope type must be set to sub-scope.

- **Own scope**: Tasks are added directly to the scope of the box (such as a program box)
- **Sub-scope**: The box doesn't have its own scope - it simply displays a section of the parent scope (for example, tasks are added to the main project box and later divided into Program Increments and Iterations). If you add a task to such a box, it is automatically added to its parent.

In most cases, the scope type of Program Increments and Iterations is set to sub-scope.

Image — asset pipeline pending  
safe-art-type-column.png

### Project in a portfolio box

A Portfolio box can contain multiple program boxes, each with its scope.

Set the portfolio box scope type to None.

You cannot generate a Velocity report for multiple separate program boxes. However, you can create a Velocity report in a Portfolio box, but you will need to limit the report to one project.

Image — asset pipeline pending  
velocity-project.png

## Story Point conversion set to 0

When a team is still learning to estimate its velocity, the conversion ratio changes from sprint to sprint. You may prefer to show the velocity of future iterations as unknown (=0) and wait for the scrum master to later enter the correct value based on historic data (capacity planning tab of the Board module).

For example:

Story Point conversion = 0.

Image — asset pipeline pending  
velocity-for-team-alfa.png

The planned capacity of a team = 0 until manually changed.

Image — asset pipeline pending  
safe-art-team-alfa.png

## Additional use cases (mistakes to avoid)

### No lower-level boxes

| **Report created in Iteration 1.1** | **Result** |
| --- | --- |
| **lowest available level** | **none** |
| **Included boxes** | **none** |
| **all on the same level** | **n/a** |

Iteration 1.1 has no child boxes.

Image — asset pipeline pending  
contentId-1918833281

As a result, the Velocity report created in Iteration 1.1 shows no data.

Image — asset pipeline pending  
iteration-1-1.png

### Iteration nested under Iteration

| **Report created in "SAFe ART (Smart house)"** | **Result** |
| --- | --- |
| **lowest available level** | **Iteration** (3rd level under the main program box) |
| **Included boxes** | **Iteration 1.3.1** (the only 3rd-level box nested under the main program box) |
| **all on the same level** | Other iterations are on the 2nd level - they won't be included |

Depending on the setup, you could create a structure like this:

Image — asset pipeline pending  
iteration-1-3-1.png

In this case, Iteration 1.3.1 is the lowest level under SAFe ART (Smart house). The report includes only boxes on the same level, so all other Iterations are omitted:

Image — asset pipeline pending  
safe-smart-house.png