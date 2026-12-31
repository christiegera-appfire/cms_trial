# Scatterplot reports

Scatterplot reports help you understand how long work items take to complete and how effectively your team meets SLA targets.

Averages can hide the work items that cause the most trouble. By displaying individual completed work items or SLA cycles as points on an interactive chart, Scatterplot reports help you understand typical performance, identify outliers, and track changes over time.

![SLA-based report example.](/cms_trial/assets/b291898e-6ec5-475f-8352-ee98eddeef87.png)

Use Scatterplot reports to:

- **Set delivery expectations backed by data.** Use historical performance and percentile lines to establish Service Level Expectations (SLEs), such as "85% of our requests are resolved within six days."
- **Investigate delays.** Identify work items that take significantly longer than others and explore potential causes.
- **Assess SLA targets.** Understand whether your team consistently meets its targets comfortably or completes work just before a breach.
- **Evaluate process changes.** Compare the distribution of results before and after a change to assess whether performance has improved.

## Choose a report type

Scatterplot reports support two types of analysis:

| **Report type** | **What it shows** | **When to use it** |
| --- | --- | --- |
| **Workflow-based** | How long work items take to move between selected workflow statuses. | Identify delays, forecast delivery times, and track workflow performance. |
| **SLA-based** | SLA cycle time expressed as a percentage of the SLA target. | Investigate breaches, compare SLA performance, and assess service commitments. |

Both report types display individual results as points on an interactive chart. You can explore trends, investigate outliers, and compare performance across different work item fields.

![Side-by-side comparison of a Workflow-based scatterplot measuring cycle time and an SLA-based scatterplot measuring cycle time as a percentage of the SLA target.](/cms_trial/assets/e92f5e3f-0d81-4ac9-a97d-f9d3e09c3f5e.png)

**Not sure which report type to choose?**

Use a Workflow-based report to understand how your process performs and an SLA-based report to understand how your team performs against a commitment. You can use both to improve your processes while monitoring service commitments.

## Workflow-based use cases

### Forecast delivery times

**Situation:** A product manager asks when a bug is likely to be fixed if the team starts working on it today.

**How to use the report:** Create a Workflow-based report from *In Progress* to *Done* for bugs completed over the last 90 days. Review the 85th percentile line.

![Scatterplot with median, 85th, and 95th percentile lines illustrating how historical cycle times can inform service level expectations (SLEs).](/cms_trial/assets/e1ab5180-361e-4bdd-888c-0ba3cfa4a944.png)

**Outcome:** If the 85th percentile is six days, you can establish a data-based expectation that similar bugs are likely to be completed within six days of starting, with approximately 85% probability.

### Investigate unusually long cycle times

**Situation:** Most stories are completed within a week, but some take more than a month.

**How to use the report:** Explore the points above the 95th percentile line. Use the **Breakdown** table to group results by fields such as Assignee or Priority, and open individual work items to investigate their history.

**Outcome:** Identify potential causes of delays, such as lengthy reviews, reopened work items, or dependencies on other teams.

### Measure the impact of a process change

**Situation:** Your team introduced a work-in-progress (WIP) limit in October and wants to know whether it improved delivery performance.

**How to use the report:** Set the reporting period to include the months before and after the change. Compare the height and spread of the points on either side of the change date.

![Scatterplot comparing cycle times before and after introducing a work-in-progress limit, showing shorter and more predictable delivery times after the change.](/cms_trial/assets/69815dbc-966d-4115-a765-16f9ca05f86e.png)

**Outcome:** Lower, more tightly grouped points after the change may indicate shorter and more predictable cycle times.

## SLA-based use cases

### Assess whether SLA targets are realistic

**Situation:** Your service desk regularly meets its eight-hour resolution SLA, but agents report constant pressure to meet the deadline.

**How to use the report:** Create an SLA-based report and examine how the points are distributed relative to the 100% target line.

**Outcome:** If most SLA cycles are completed between 85% and 100% of their target time, your team may have limited capacity to absorb unexpected delays. If most cycles are completed below 40%, there may be an opportunity to review the target. Use these insights to inform discussions about SLA targets, staffing, and workload.

![SLA-based scatterplot highlighting completed SLA cycles below, close to, and above the 100 percent SLA target line.](/cms_trial/assets/13f5a1ff-7084-4c70-b15a-6b29b53ae6a3.png)

### Investigate an increase in SLA breaches

**Situation:** SLA breaches have increased this month, and you need to understand why.

**How to use the report:** Explore the points above the 100% target line. Use the **Breakdown** table to group results by fields such as Assignee, Priority, or Request type.

**Outcome:** Identify whether breaches are concentrated among particular teams, assignees, or request types, and investigate where improvements are needed.

### Report service performance to customers

**Situation:** You're preparing a quarterly service review for a key customer.

**How to use the report:** Filter the report to include the customer's work items for the quarter and review the 85th and 95th percentile lines.

**Outcome:** Provide more meaningful insights than a simple met or breached count. For example, "95% of your SLA cycles were completed within 70% of the agreed target time."

## Get started

[**Create a Scatterplot report**](/cms_trial/space/TTSC/3759145173/Create+a+Scatterplot+report/)

Learn how to configure a Workflow-based or SLA-based report, choose which work items to include, and generate your results.

[**Analyzing Scatterplot reports**](/cms_trial/space/TTSC/3759112393/Analyze+a+Scatterplot+report/)

Learn how to interpret the chart and performance metrics, investigate individual results, filter data, and export or share reports.