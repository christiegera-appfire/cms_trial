# Configure time series

## About time series

Time series are collections of data points based on your issues’ date fields – for example, the number of issues due for each week of the current quarter or the monthly SLA %Met ratio of the last year. The data points can be based on issue counts or values computed from issue fields. JQL filters can optionally be used to limit series to subsets of issues.

The time series can be displayed as line charts with the [Rich Filter Time Series Chart](/cms_trial/space/RFCDOC/783942364/The+Rich+Filter+Time+Series+Chart+Gadget/) or tables with the [Rich Filter Statistics](/cms_trial/space/RFCDOC/783941781/The+Rich+Filter+Statistics+Gadget/) gadget. Several time series can and are generally displayed simultaneously in the same gadget, allowing users to compare and identify trends and correlations between series.

Image — asset pipeline pending  
Dashboard displaying time series as line charts with Rich Filter Time Series Chart gadget.

Image — asset pipeline pending  
Dashboard view showing time series displayed in Rich Filter Statistics gadget tables and charts.

## Time series key attributes

You can add new and see existing time series and their configuration in the*Time series*section of your rich filter.

Image — asset pipeline pending  
Time series section in Rich Filters for Jira Dashboards showing existing series and configuration.

The **key attributes** of a time series are:

| **Attribute** | **Description** |
| --- | --- |
| **Name** | Each time series has a **name** that must be unique among the time series within the rich filter. |
| **Color** | The selected color will be used to display the series in some of the rich filter gadgets. |
| **Series** | Each time series is based on a date field, which is used to identify the issues contributing to each data point.  SLA Time Series The user can also select any SLA field as the base for the time series. Each SLA option behaves like a date field representing the completion date of the SLA (only issues with completed SLAs are taken into account; the completion date of the last SLA cycle is used). |
| **Base value** | The value on which the data points are based. This can be Issue Count, numeric and time-tracking fields, SLA values (see below), [custom values](/cms_trial/space/RFCDOC/783942033/Configure+custom+values/), or [custom ratios](/cms_trial/space/RFCDOC/783942266/Configure+custom+ratios/).  SLA Time Series If the series are based on SLA fields, then the following SLA values become available:   - *SLA Completed* – returns the issues for which the SLA is completed - *SLA Met* – returns the issues for which the SLA is completed and met - *SLA Breached* – return the issues for which the SLA is completed and breached - *SLA %Met* – return the percentage of issues for which the SLA is met out of the issue for which the SLA is completed - *SLA %Breached* – returns the percentage of issues for which the SLA is breached out of the issues for which the SLA is completed - *SLA Average* – displays the average completion time for the issues that have their SLA completed   In all the cases, only the issues with the SLA completed are considered, and only the last cycle is included in any computation. |
| **Value type**  Displayed in the time series table | The *value type* is automatically computed based on the *base value*. The possible *value types* are:   - Issue Count – for series based on the number of issues, directly (Issue Count) or through [custom values](/cms_trial/space/RFCDOC/783942033/Configure+custom+values/) - Numeric – for series based on numeric fields, directly or through [custom values](/cms_trial/space/RFCDOC/783942033/Configure+custom+values/) - Time Tracking – for series based on time tracking fields, directly or through [custom values](/cms_trial/space/RFCDOC/783942033/Configure+custom+values/) - SLA Average – for series based on SLA averages - Ratio – for series based on SLA ratios or on [custom ratios](/cms_trial/space/RFCDOC/783942266/Configure+custom+ratios/)   The *value type* is pertinent in the [Rich Filter Time Series Chart](/cms_trial/space/RFCDOC/783942364/The+Rich+Filter+Time+Series+Chart+Gadget/) gadget, where the time series plotted together on the same chart must have the same *value type*. |
| **JQL** | You can optionally define a JQL query to filter the issues contributing to the time series. Only the issues satisfying this query will be taken into account when calculating the data points. |

## Add and edit time series

The **Time Series** section of your rich filter lets you perform the following operations:

### 1. **Add a new time series**

1. Click the **Create time series** button at the top-right of the page.

   Image — asset pipeline pending  
   Create time series button at the top-right of the Rich Filters configuration page.
2. Type a **Name**, select a color, **Series**, and a **Base value**, and optionally type a **JQL** query, then click **Create**.

   Image — asset pipeline pending  
   Time series creation form with fields for name, color, series, base value, and optional JQL query.

You can add up to 100 time series in each rich filter.

### 2. **View or edit a time series**

Click the **Edit** (▢) icon next to a time series to view or edit its configuration.

Image — asset pipeline pending  
Edit icon next to a time series name in Rich Filters for Jira Dashboards configuration.

### 3. **Reorder the time series**

Hold the pointer over the queue's **Grid** (▢) icon, then drag up or down to the new position.

Image — asset pipeline pending  
Grid icon for reordering a time series in Rich Filters for Jira Dashboards configuration.

### 4. **Delete a time series**

Click the **Delete** (▢) icon next to the time series name.

Image — asset pipeline pending  
Delete icon next to a time series name in Rich Filters for Jira Dashboards configuration.

## Computed time series

Users can define *unresolved* *time series, a* special type of time series, falling under the *Computed* category. Unlike the other time series based on a date field, *unresolved time series* are computed as the difference between *Created* and *Resolved* time series. *Unresolved time series* allows users to monitor the size of the backlog easily.

To create an unresolved time series, start by creating one as described in [Adding & Editing Time Series](/wiki/pages/resumedraft.action?draftId=783942356#ConfiguringTimeSeries-section3) and then select the *Unresolved* option in the *Series* drop-down menu. The option is available under the *Computed* category:

Image — asset pipeline pending  
Rich Filters time series configuration form with Unresolved option in Series drop-down menu.

The newly created unresolved time series can then be displayed in rich filter gadgets like any other time series. In the example below, the Unresolved time series is used in a rich filter time series *gadget*. The gadget enables users to track the trend of unresolved issues within a specific time range by monitoring the unresolved issues of each aggregation period.

Image — asset pipeline pending  
Rich Filters time series chart gadget displaying Unresolved time series as line chart.

## **Use time series in Rich Filter gadgets**

Below, we provide the list of rich filter gadgets that can display time series:

- **Rich Filter Time Series Chart** gadget – it displays the time series as line charts

  Image — asset pipeline pending  
  Rich Filters Time Series Chart gadget showing time to resolution data as line charts.

Check the [Rich Filter Time Series Chart Gadget](/cms_trial/space/RFCDOC/783942364/The+Rich+Filter+Time+Series+Chart+Gadget/) documentation page to see how to configure the gadget.

- **Rich Filter Flexi Chart** gadget

Image — asset pipeline pending  
Rich Filters Flexi Chart gadget displaying time series data in customizable chart format.

Check the [Rich Filter Flexi Charts Gadget](/cms_trial/space/RFCDOC/783941863/The+Rich+Filter+Flexi+Charts+Gadget/) documentation page to see how to configure the gadget.

- **Rich Filter Statistics** gadget – it displays the time series in table format.

  Image — asset pipeline pending  
  Rich Filters Statistics gadget displaying time series data in table format with values.

Check the [Rich Filter Statistics Gadget](/cms_trial/space/RFCDOC/783941781/The+Rich+Filter+Statistics+Gadget/) documentation page to see how to configure the gadget.

- **Rich Filter Two-Dimensional Statistics** gadget

Image — asset pipeline pending  
Rich Filters Two-Dimensional Statistics gadget showing data breakdown by time and assignee.

Check the [Rich Filter Two Dimensional Statistics Gadget](/cms_trial/space/RFCDOC/783941803/The+Rich+Filter+Two+Dimensional+Statistics+Gadget/) documentation page to see how to configure the gadget.