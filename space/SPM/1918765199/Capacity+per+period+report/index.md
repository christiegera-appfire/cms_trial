# Capacity per period report

The Capacity per Period report provides a comprehensive view of your resource utilization by comparing team availability against scheduled workloads over specific time intervals. This report empowers resource managers and team leads to identify bottlenecks, reallocate tasks, and balance workloads to ensure optimal delivery without over-allocating teams.

| **Field** | **Description** |
| --- | --- |
| Name | Name of the report. |
| Category | You can group capacity by:   - total (this report lets you see a total sum calculated for a given period of time, which is not possible in the Resources module. The capacity/workload total lets you easily see if a workload in a given project is above or below capacity) - per skill - per team - per user. |
| Value | Conditional field (unavailable for the reports in the Total category).  Select a skill, team, or user the report will be generated for. |
| Aggregation | You can aggregate capacity data by:   - total - week - month. |
| Start/end date | Optional field. Specify the time window a report will cover. Data outside of the specified period is omitted in the calculation. |

![Capacity chart](/cms_trial/assets/72e616fa-4a5d-47ec-bc78-dea7c3dfe6b4.png)

## Report data

The report data is expressed as a number of hours.

The report is based on:

- Capacity (as calculated in the Resources module - if capacity was overwritten in the capacity panel of the Board module, it is ignored)
- Workload (based on the Original Estimate, but can be overwritten).

| **Column** | **Data** |
| --- | --- |
| 1st column | Total capacity |
| 2nd column | Distributed workload (used capacity) |
| 3rd column | Remaining capacity (when the distributed workload exceeds total capacity, the number can be negative) |

### Workload

Workload is based on the Original Estimate.

In the "manual" contouring mode you can distribute more or fewer workload hours than the Original Estimate suggests. Only the distributed workload is considered when generating a report.

![Contouring mode set to Manual](/cms_trial/assets/f1adba24-87f7-4866-b7b1-404cb1904837.png)

Workload contouring can affect the report.

Expand an example

The Original Estimate is set to 8h.

![Original estimate set to 8](/cms_trial/assets/df46dfb0-2965-498a-b200-dc7c668f9773.png)

Task duration is 4 days (based on the start/end dates).

![A task highlighted in Resources panel](/cms_trial/assets/2d33234f-eaa4-4d5f-92a4-b150e490d475.png)

The task begins on the last two working days of the month.

![Resource panel, workload highlighted](/cms_trial/assets/77bc3e14-7e8e-4d41-b613-4e58b7aeb1b9.png)

The workload contouring is set to Front-loaded.

![Countouring mode, front loaded](/cms_trial/assets/9fa44190-0cc4-4848-882e-81228bfb3fa7.png)

Result:

In a monthly report, the entire workload is distributed to April. The task contributes zero workload in the May report.

![Workload for a week](/cms_trial/assets/52db9664-546f-4997-b5ba-39b6ba915278.png)

### Limitations

The report covers only data that fits within the box period. Using the date range filter won't expand the report beyond the box's start/end date. If your tasks extend beyond the box period, update the box start/end date to include all your tasks.

## Portfolio box

In a portfolio, you need to select the box a report will cover.

![Capacity report form, Project highlighted.](/cms_trial/assets/50cebfbf-5567-440b-82f5-f6f2066be367.png)![Portfolio in project tree](/cms_trial/assets/5aa372ed-c0c7-43ae-a1a9-1ba19452f71e.png)