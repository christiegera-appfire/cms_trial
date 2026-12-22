# Capacity per period report

The Capacity per Period report provides a comprehensive view of your resource utilization by comparing team availability against scheduled workloads over specific time intervals. This report empowers resource managers and team leads to identify bottlenecks, reallocate tasks, and balance workloads to ensure optimal delivery without over-allocating teams.

| **Field** | **Description** |
| --- | --- |
| Name | Name of the report. |
| Category | You can group capacity by:   - total (this report lets you see a total sum calculated for a given period of time, which is not possible in the Resources module. The capacity/workload total lets you easily see if a workload in a given project is above or below capacity) - per skill - per team - per user. |
| Value | Conditional field (unavailable for the reports in the Total category).  Select a skill, team, or user the report will be generated for. |
| Aggregation | You can aggregate capacity data by:   - total - week - month. |
| Start/end date | Optional field. Specify the time window a report will cover. Data outside of the specified period is omitted in the calculation. |

Image — asset pipeline pending  
Capacity chart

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

Image — asset pipeline pending  
Contouring mode set to Manual

Workload contouring can affect the report.

Expand an example

The Original Estimate is set to 8h.

Image — asset pipeline pending  
Original estimate set to 8

Task duration is 4 days (based on the start/end dates).

Image — asset pipeline pending  
A task highlighted in Resources panel

The task begins on the last two working days of the month.

Image — asset pipeline pending  
Resource panel, workload highlighted

The workload contouring is set to Front-loaded.

Image — asset pipeline pending  
Countouring mode, front loaded

Result:

In a monthly report, the entire workload is distributed to April. The task contributes zero workload in the May report.

Image — asset pipeline pending  
Workload for a week

### Limitations

The report covers only data that fits within the box period. Using the date range filter won't expand the report beyond the box's start/end date. If your tasks extend beyond the box period, update the box start/end date to include all your tasks.

## Portfolio box

In a portfolio, you need to select the box a report will cover.

Image — asset pipeline pending  
Capacity report form, Project highlighted.

Image — asset pipeline pending  
Portfolio in project tree