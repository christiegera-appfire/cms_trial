# Capacity calculation

## Introduction

The capacity of the resources is calculated based on [workload plans](/cms_trial/space/SPM/1918506352/Workload+plans/) and non-working days resulting from [holiday plans](/cms_trial/space/SPM/1918505164/Holiday+plans/) and individual [absences](/cms_trial/space/SPM/1918764834/Absences/).

![Screenshot of the Capacity option enabled in the Resources module.](/cms_trial/assets/41585b40-99c3-4807-822f-604efd2ded10.png)

## Individual capacity

The formula for calculating the capacity of an individual resource:

*Individual capacity per day = sum of (working hours per day - team availability per day)*

Currently, availability across different teams is not validated, so the total availability across different teams can exceed 100%.

Capacity = working hours specified in the workload plan - non-working days (in other words, how much of the total work can a resource do in a period).

Example: Kate works eight hours a day. Her standard workday capacity is eight hours. If Monday is a national holiday and she has a day off, her Monday capacity is 0h.

**The calculation of individual capacity considers team members' availability across all teams.**

Example: Kate is assigned 50% availability in the Agile team. Her capacity as an individual for a standard workday mentioned above is four hours. Team Agile gains four hours of capacity. In other words, half of Katie's capacity was allocated to the team effort. Her capacity as an individual has been reduced.

Individual capacity = Workload Plan value - Team allocation

If a resource is assigned to a team 100%, their individual capacity is synonymous with team capacity. So it's 100% (not 0h).

### Individual capacity in portfolio boxes

Individual capacity in [none scope boxes](/cms_trial/space/SPM/1918537743/None+(aggregations+only)/) such as the root (Home) and portfolio boxes presents:

- The user’s calendar capacity if the user is not assigned to any team.
- The user’s calendar capacity if the sum of the user’s team capacities is greater than the user’s calendar capacity.
- The sum of the user’s team capacities if the sum of the user’s team capacities is less or equal to the user’s calendar capacity.

Workload cell coloring is calculated based on the capacity selected above.

See the example

Collin is assigned to 2 different teams simultaneously. His team capacity is 40 hours per week because his work limit is 40 hours (calendar capacity).

### Individual capacity in different grouping combinations

The following table presents the capacity calculation for an individual depending on the selected [grouping combination](/cms_trial/space/SPM/1918701793/Swimlanes+and+grouping/) in the Resources module.

calendar - Capacity calculated based on calendar availability.

Teams - Capacity calculated from a user’s allocation to teams within the box.

limitation - If team-based capacity is less than or equal to the calendar capacity, the team-based capacity is displayed. If team-based capacity is greater than the calendar capacity, the calendar capacity is displayed.

| **Case** | **Swimlane** | **Program**  (own-scope boxes)  Unit: Man-days | **Portfolio**  (none-scope boxes)  Unit: Man-days | **Any box**  (any box type)  Unit: % |
| --- | --- | --- | --- | --- |
| An individual is not allocated to any team | Individuals | calendar | calendar | N/A |
| Individuals then Teams | calendar | calendar | N/A |
| Individuals then Projects | calendar | calendar | N/A |
| Individuals then Skills | calendar | calendar | N/A |
| An individual is allocated to teams; allocation equals 100% (or less) | Individuals | Teams | Teams | Teams |
| Individuals then Teams | Teams | Teams | Teams |
| Individuals then Projects | Teams | Teams | Teams |
| Individuals then Skills | Teams | Teams | Teams |
| An individual is allocated to teams; allocation is greater than 100% | Individuals | Teams | limitation | Teams |
| Individuals then Teams | Teams | limitation | Teams |
| Individuals then Projects | Teams | limitation | Teams |
| Individuals then Skills | Teams | limitation | Teams |

## Team capacity

The formula for calculating the capacity of a team:

*Team capacity per day = sum of individual capacities of team members per day.*

Team capacity = 8h +4h (8h\*100% + 8h\*50%) = 12h

## Capacity = 0

Capacity is equal to 0 when a resource is unavailable on a given day (because of Workload Plans, Holiday Plans, or individual Absences).

The related user’s capacity is automatically set to 0 when the user is archived.

**Capacity can equal 0 for an individual or a Team.**

In that situation, in the Resource grid (resources module) and the Resource Panel (Gantt module), the App uses the following algorithm (applies only for tasks that have automatic contouring mode):

- **The task effort****is****distributed** **between non-working days** of the resource **if all days****from the task's period are non-working days** (sum of capacity from that period is 0),
- **The task effort****is not****distributed** **between non-working days** of the resource **if only a part****of the task's period consists of non-working days** (the sum of capacity from that period is >0).  
  In that case, task effort is distributed only between working days.

As a result, if the capacity (of a resource or a team) is 0 and there are some tasks with effort estimation in that period:

- In the Resource grid, the Workload cell is red, and it displays the Workload distributed according to the above algorithm.
- In the Resource Panel, the Workload cell is visible, red, and displays Workload distributed according to the above algorithm.

In the example below, the capacity of a resource = 0 (because of a week-long absence).

![Screenshot of a resource whose capacity is 0 in the Resources module.](/cms_trial/assets/908d1ea9-457e-4e0c-aab4-fd2c27dea01d.png)

**This algorithm is practical to present resource overload in the following cases:**

1. "Incorrect" allocation of a Resource to a Box (Availability of a Team Member is not matched with the task assignment of this Member in this Box, e.g., Availability=0%).
2. Tasks are assigned to a Resource with a long absence (e.g., sick leave, maternity leave, etc.)
3. The team has no Members

## Capacity details

After clicking on the capacity cell, you see a dialog box containing information on the main factors that make up daily capacity:

- Workload Plans
- Efficiency
- Holiday plans and their impact
- Absences
- Availability in teams

To see the capacity details:

1. Go to the **Individuals** view in the Resources module.
2. Check the **Capacity** option in the **View**menu.
3. Set the **Aggregation**of the time period to **Daily**.

   ![Screenshot of the Capacity details window in the Resources module.](/cms_trial/assets/5485abdd-7478-4eb7-8753-52b25792cddd.png)

### Capacity pop-up elements

| **Element** | **Description** |
| --- | --- |
| Date | Capacity is always checked for a particular day - date information is listed in the top right corner. image-20240118-080607.png |
| Working day/ day off | Information about whether a resource is working on a given day image-20240118-080623.png |
| Resource name and avatar | contentId-1918765081 |
| Capacity | contentId-1918765081 |
| Factors and details | Relevant elements that lead to a particular capacity are listed. contentId-1918765081 |

### Factors

The window with capacity details is divided into sections representing each factor - some sections are not shown if they are irrelevant in a given case.

- **Workload Plan** and team memberships sections are shown only if there is no Absence and nothing is planned in the Holiday Plan that would make that day a day off.
- **Absences** section is shown only if there is an absence planned for that day.

  - The user is not informed about the absence type and comments attached, as it might contain personal data. Details are available in Administration.
- **Holiday Plan** section - shown only if something is planned for that day in the Holiday Plan; if it is a regular day, the section disappears.

See the example

For example, when capacity = 0, you see the factors that lead to this result.

Case 1: Absences

![contentId-1918765081](/cms_trial/assets/39db79ec-b2a6-4942-b278-410dee514212.png)

Case 2: workload plan (resource doesn't work the weekends.

![contentId-1918765081](/cms_trial/assets/0f71beb1-498e-4e39-a5ba-a59b08454a75.png)

Team memberships are influenced by filters on the Resources module:

- Team XYZ members (team filters)
- All team members
- Individuals with tasks

### Capacity exceeds workload plan hours

Such a situation is possible if the availability of a resource in teams exceeds 100% (across all Boxes in the App). This situation is marked in the Resources and Teams module with a **yellow border around an avatar**.

![image-20240118-080718.png](/cms_trial/assets/14cc96d6-9b82-4939-8b49-20afde85f6cd.png)![image-20240118-080734.png](/cms_trial/assets/bff845bb-a68d-451e-a2e4-800444e165da.png)

To calculate the "Capacity allocation" and "Work progress" aggregations, the system imports the number of hours per day and hours per week from the host platform's global Time Tracking configuration.