# Configure custom ratios

## About custom ratios

Custom ratios are computed user-defined outputs that can be used in rich filter gadgets. They are defined as ratios, with a numerator and a denominator**,** which can be based on issue count or numeric & time tracking fields. Optional JQL filtering conditions can filter the contributing issues for the numerator and/or the denominator. Custom ratios can thus be used to compute ratios of different values.

Below is an example of a *Rich Filter Simple Gauges* gadget that displays two gauges based on custom ratios: *Completion rate* and *Work ratio*.

Image — asset pipeline pending  
Rich Filters for Jira Dashboards Simple Gauges gadget displaying completion rate and work ratio.

## Custom ratios key attributes

The **Custom ratios** section of your rich filter lets you add new custom ratios and view existing ones and their configurations.

Image — asset pipeline pending  
Rich Filters for Jira Dashboards custom ratios section showing list of configured ratios.

The **key attributes** of a custom ratio are:

| **Attribute** | **Description** |
| --- | --- |
| **Name** | Each custom ratio has a **Name** that must be unique among the custom ratios within the rich filter. |
| **Color** | The selected color will be used to display the ratio in some of the rich filter gadgets. |
| **Numerator**  **Base value** | The value on which the numerator of your custom ratio is based is selected among Issue Count or numeric and time-tracking fields.  Image — asset pipeline pending Rich Filters for Jira Dashboards custom ratio numerator base value selector for issue count and fields. |
| **Numerator**  **JQL** | You can optionally define a JQL query to filter the issues contributing to the numerator of the custom ratio. Only the issues satisfying this query will be taken into account when calculating the numerator. |
| **Denominator**  **Base value** | The value on which the denominator of your custom ratio is based. The numerator and the denominator can be based on the same field or two different fields of the same type. The denominator can also be a constant (fixed value), which you enter when defining the custom ratio.  The available options for the denominator base value depend on the selected numerator base value:  [Unmapped macro: nested-table — no content to fall back on]  Image — asset pipeline pending Rich Filters for Jira Dashboards custom ratio denominator base value selector based on numerator. |
| **Denominator**  **JQL** | You can optionally define a JQL query to filter the issues contributing to the custom ratio's denominator. Only the issues that satisfy this query will be considered when calculating the denominator. |
| **Display format** | Specifies the format used to display custom ratios in the rich filter gadgets. The available options are:   - Percentage – for example, if the value is 3/10, the gadget displays 30% - Ratio – for example, if the value is 3/10, the gadget displays 0.3   If the *Ratio* option is selected, you can further select how many decimals by selecting from 0 to 6 decimal places.  Image — asset pipeline pending Rich Filters for Jira Dashboards custom ratio display format selector with decimal place options.  Independent of this setting, custom ratios are always displayed as percentages in gauge gadgets. |

## Add and edit custom ratios

The *Custom ratios* section of your rich filter lets you perform the following operations:

### 1. **Add a new custom ratio**

1. Click the **Create custom ratio** button at the top-right of the page.

   Image — asset pipeline pending  
   Rich Filters for Jira Dashboards Create custom ratio button in top-right of configuration page.
2. Type a **Name**, select a color, configure the **Numerator** and **Denominator**, choose the **Display format**, and click **Create**.

   Image — asset pipeline pending  
   Rich Filters for Jira Dashboards dialog to create custom ratio with name, color, numerator, denominator, and format.

You can add up to 100 custom ratios in each rich filter.

### **2. View or edit a custom ratio**

Click the **Edit** (▢)icon next to a custom ratio. to view or edit its configuration. Depending on your rights, you can edit or only view the queue.

Image — asset pipeline pending  
Rich Filters for Jira Dashboards edit icon next to custom ratio for viewing or editing configuration.

### 3. **Reorder the custom ratios**

Hold the pointer over the queue's **Grid** (▢) icon, then drag the custom ratio up or down to the new position.

Image — asset pipeline pending  
Custom ratio reordering interface with Grid icon and drag control to change position.

### **4. Delete a custom ratio**

Click the **Delete** (▢) icon next to the custom ratio.

Image — asset pipeline pending  
Delete icon next to a custom ratio in Rich Filters for Jira Dashboards configuration.

## **Use custom ratios in Rich Filter gadgets**

Below, we provide the list of rich filter gadgets that can display custom ratios:

- The **Rich Filter Simple Gauges** gadget displays gauges based on three custom ratios: *Completion rate, Work ratio,* and *SLA %Met*:

Image — asset pipeline pending  
Rich Filter Simple Gauges gadget displaying three custom ratios - Completion rate, Work ratio, and SLA Met.

Check the [Rich Filter Simple Gauges Gadget](/cms_trial/space/RFCDOC/783942228/The+Rich+Filter+Simple+Gauges+Gadget/) documentation page to see how to configure the gadget.

- The **Rich Filter Smart Gauges** gadget displays for each team (defined in a [smart filter](/cms_trial/space/RFCDOC/783941713/Configure+smart+filters/)) a gauge representing a custom ratio named *Work ratio*:

Check the [Rich Filter Smart Gauges Gadget](/cms_trial/space/RFCDOC/783942246/The+Rich+Filter+Smart+Gauges+Gadget/) documentation page to see how to configure the gadget.

- The **Rich Filter Statistics** gadget displays two custom ratios, Completion rate, and Work ratio, aggregated by the issue field Priority:

Image — asset pipeline pending  
Rich Filter Statistics gadget showing Completion rate and Work ratio custom ratios aggregated by Priority.

Check the [Rich Filter Statistics Gadget](/cms_trial/space/RFCDOC/783941781/The+Rich+Filter+Statistics+Gadget/) documentation page to see how to configure the gadget.

- The **Rich Filter Two**[-](/cms_trial/space/RFCDOC/783941781/The+Rich+Filter+Statistics+Gadget/)**Dimensional Statistics** gadget displays a custom ratio named *SLA %Met*, aggregated by the issue field Priority and a [smart filter](/cms_trial/space/RFCDOC/783941713/Configure+smart+filters/) named Team:

Image — asset pipeline pending  
Rich Filter Two-Dimensional Statistics gadget displaying SLA Met ratio aggregated by Priority and Team.

Check the [Rich Filter Two Dimensional Statistics Gadget](/cms_trial/space/RFCDOC/783941803/The+Rich+Filter+Two+Dimensional+Statistics+Gadget/) documentation page to see how to configure the gadget.

- The **Rich Filter Flexi Chart** gadget display[s](/cms_trial/space/RFCDOC/783941803/The+Rich+Filter+Two+Dimensional+Statistics+Gadget/) the *Completion rate* custom ratio broken down by assignees.

Image — asset pipeline pending  
Rich Filters for Jira Dashboards Flexi Chart gadget displaying completion rate custom ratio by assignee.

Check the  [Rich Filter Flexi Charts Gadget](/cms_trial/space/RFCDOC/783941863/The+Rich+Filter+Flexi+Charts+Gadget/) documentation page to see how to configure the gadget.

- The **Rich Filter Time Series Chart** gadget displays two time series: *Work ratio* and *Resolved issues.*

Image — asset pipeline pending  
Rich Filters for Jira Dashboards Time Series Chart gadget displaying work ratio and resolved issues over time.

Check the [Rich Filter Time Series Chart Gadget](/cms_trial/space/RFCDOC/783942364/The+Rich+Filter+Time+Series+Chart+Gadget/) documentation page to see how to configure the gadget.