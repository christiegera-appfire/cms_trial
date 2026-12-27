# Set SLA targets based on asset criticality

🤔 **Context:** Not all IT assets are equally critical to business operations. A production database may require immediate attention, while a development server can tolerate longer resolution times.

🌧️ **User problem:** Work item priorities alone may not reflect the business criticality of the affected asset. Maintaining separate SLA goals for different assets also increases administrative effort.

☔ **Solution:** Use Assets-based SLA durations in Time to SLA.

With the Assets integration, you can store resolution targets directly on your Assets objects based on their business criticality.

For example:

| **Asset** | **Criticality** | **ResolutionTarget** |
| --- | --- | --- |
| Production database | Critical | 1h |
| Application server | High | 4h |
| Development server | Low | 8h |

To implement this scenario:

1. Create a text attribute named `ResolutionTarget` on your Assets object type and populate it with the appropriate duration for each asset.
2. Create a Time to resolution SLA in Time to SLA.
3. Select **Assets-based Duration** as the **Goal Target Type**.
4. Select the Assets object field and enter `$.ResolutionTarget` in **Duration attribute**.
5. Preview your configuration and save the SLA.

For detailed instructions, see **Configure Assets-based SLA goals**.

When an agent selects the production database on an incident, Time to SLA applies a one-hour resolution target. An incident affecting the development server receives an eight-hour target, even if both work items have the same Jira priority.

## Problem solved!

You can align SLA targets with the business criticality of your assets, prioritize time-sensitive incidents, and maintain service requirements centrally in Assets without creating separate SLA configurations for each asset.