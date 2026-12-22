# October 25, 2021

In this release:

## Dynamic filters based on dates

Dynamic filtering, one mechanism by which [Rich Filter Controller](/cms_trial/space/RFCDOC/783941745/The+Rich+Filter+Controller+Gadget/) gadgets allow dashboard users to easily filter issues, now supports date and date time fields.

The configuration is as easy as any other field – in the rich filter configuration, simply add dynamic filters based on the date or date time fields you want to filter.

For dashboard users, filtering on dates is easy and intuitive: a click on the date dynamic filter in the controller reveals the From and To fields for the date limits. One or both of these fields can be filled with a calendar date by selecting it in a date picker or typing it in the field. It is also possible to type a time relative to the present, using the format accepted by the JQL (e.g., "3d", "-2w 3d 4h").

Image — asset pipeline pending  
Date dynamic filter control showing From and To date fields with calendar picker.

For more information about *dynamic filters*, have a look at [Configuring Dynamic Filters](/cms_trial/space/RFCDOC/783941707/Configure+dynamic+filters/).

## Statistics and charts based on dates

The [Rich Filter Statistics](/cms_trial/space/RFCDOC/783941781/The+Rich+Filter+Statistics+Gadget/), [Two Dimensional Statistics](/cms_trial/space/RFCDOC/783941803/The+Rich+Filter+Two+Dimensional+Statistics+Gadget/), and [Flexi Charts](/cms_trial/space/RFCDOC/783941863/The+Rich+Filter+Flexi+Charts+Gadget/) gadgets can now aggregate issue data by date and date time fields.

The configuration is flexible, with multiple options for the *aggregation periods* (from days to years) and for the *time range*:

Image — asset pipeline pending  
Image

An *auto* mode is also available, which dynamically adjusts the parameters to produce the most granular yet complete statistics (i.e., with the appropriate aggregation period so that all the relevant issues are included).

As with any other breakdown, date-based statistics and charts can compute results based on Issue Count, numeric & time-tracking fields, and [custom values](/cms_trial/space/RFCDOC/783942033/Configure+custom+values/).

Image — asset pipeline pending  
Statistics table in Rich Filters for Jira Dashboards with date-based breakdown and multiple metrics.

The *Two Dimensional Statistics* gadgets can be configured with a date or date time statistic type for one or both breakdowns.

Image — asset pipeline pending  
Two Dimensional Statistics gadget configured with date breakdown on both axes.

In the *Flexi Charts* gadgets, date-based breakdowns can be configured for the following chart types:

- 1D: *bar charts*
- 2D: *clustered bar charts* and *stacked bar charts*.

Image — asset pipeline pending  
Clustered bar chart in Rich Filters for Jira Dashboards with date-based breakdown on axes.