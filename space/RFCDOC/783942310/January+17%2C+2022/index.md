# January 17, 2022

In this release:

## Statistics, charts, and metrics based on Service Management SLA values

This release introduces statistics, metrics and charts based on the *SLA fields* provided by Jira Service Management(formerly known as *Jira Service Desk*). More precisely, the rich filters gadgets can now compute results based on the following properties of SLA fields: SLA *Met*, *Breached*, *%Met*, *%Breached*, *average duration*, and *completion date*.

## Statistics based on SLA fields

[The Rich Filter Statistics Gadget](/cms_trial/space/RFCDOC/783941781/The+Rich+Filter+Statistics+Gadget/) and [The Rich Filter Two Dimensional Statistics Gadget](/cms_trial/space/RFCDOC/783941803/The+Rich+Filter+Two+Dimensional+Statistics+Gadget/) can be configured with new values and new statistic types:

- For each SLA field, the options *Completed*, *Met*, *Breached*, *%Met*, *%Breached* and *Average* are available as values in the configuration form of the gadgets.

  Image — asset pipeline pending  
  Rich Filters for Jira Dashboards one-dimensional statistics gadget with SLA field options and metrics.

  Image — asset pipeline pending  
  Rich Filters for Jira Dashboards two-dimensional statistics gadget with SLA field options and metrics.
- The *completion date* of each SLA field is available as a *date statistic type*. This can be particularly useful when combined with SLA-related values.

  Image — asset pipeline pending  
  Rich Filters for Jira Dashboards one-dimensional statistics gadget showing SLA completion date as date statistic.

## Flexi charts based on SLA fields

[The Rich Filter Flexi Charts Gadget](/cms_trial/space/RFCDOC/783941863/The+Rich+Filter+Flexi+Charts+Gadget/) can be configured with new values and new statistic types:

- For each SLA field, the options *Completed*, *Met*, *Breached* and *Average* are available as values in the configuration form of the gadget.

  Image — asset pipeline pending  
  Donut chart showing SLA field values (Completed, Met, Breached, Average) in Rich Filters for Jira Dashboards.
- The *completion date* of each SLA field is available as a *date statistic type*. This is particularly useful when combined with SLA-related values.

  Image — asset pipeline pending  
  Date statistic display for SLA field completion dates in Rich Filters for Jira Dashboards gadget.
- For 2D flexi charts, when the completion date of an SLA field is selected on the primary breakdown, a predefined option is added to the statistic type options of the secondary breakdown: *SLA Met/Breached*.

  Image — asset pipeline pending  
  2D flexi chart with SLA Met - Breached statistic type option for secondary breakdown in Rich Filters.

## Counters based on SLA fields

[The Rich Filter Simple Counter Gadget](/cms_trial/space/RFCDOC/783941825/The+Rich+Filter+Simple+Counter+Gadget/) and [The Rich Filter Smart Counter Gadget](/cms_trial/space/RFCDOC/783942058/The+Rich+Filter+Smart+Counter+Gadget/) can be configured with new values. For each SLA field, the options *Completed*, *Met*, *Breached* and *Average* are available as values in the configuration form of the gadgets.  

[Unmapped macro: inline-media-image — no content to fall back on]

  

[Unmapped macro: inline-media-image — no content to fall back on]

## Gauges based on SLA fields

[The Rich Filter Simple Gauges Gadget](/cms_trial/space/RFCDOC/783942228/The+Rich+Filter+Simple+Gauges+Gadget/) and [The Rich Filter Smart Gauges Gadget](/cms_trial/space/RFCDOC/783942246/The+Rich+Filter+Smart+Gauges+Gadget/) can be configured with new ratios. For each SLA field, the options *%Met and* *%Breached* are available as predefined ratios in the configuration form of the gadgets.  

[Unmapped macro: inline-media-image — no content to fall back on]

  

[Unmapped macro: inline-media-image — no content to fall back on]

## Support for statistics by numeric fields

[The Rich Filter Statistics](/cms_trial/space/RFCDOC/783941781/The+Rich+Filter+Statistics+Gadget/), [Two Dimensional Statistics](/cms_trial/space/RFCDOC/783941803/The+Rich+Filter+Two+Dimensional+Statistics+Gadget/) and [Flexi Charts](/cms_trial/space/RFCDOC/783941863/The+Rich+Filter+Flexi+Charts+Gadget/) gadgets now support numeric fields as statistic type. All the existing features of these gadgets (sorting, totals, *quick charts* etc.) are compatible with statistics by numeric fields.

Image — asset pipeline pending  
Statistics gadget in Rich Filters for Jira Dashboards showing numeric field data by story points.