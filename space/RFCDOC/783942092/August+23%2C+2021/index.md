# August 23, 2021

## Working Queries in Rich Filter Gadgets

The rich filter gadgets can optionally be configured to use a gadget-specific issue-filtering JQL condition referred to as *working query*.

Defined in the gadget's configuration form, the working query is an *additional JQL query* which is permanently applied on top of the base Jira filter and any active quick filters in the controller to further filter the issues the gadget will work with. In other words, while all the linked rich filter gadgets on a dashboard have access to the same collection of issues (which is dynamically controlled by the [controller gadget](/cms_trial/space/RFCDOC/783941745/The+Rich+Filter+Controller+Gadget/)), each individual gadget can also be configured to work with a subset of this issues collection.

This powerful feature allows you to configure each gadget to be precisely tailored to the intended use, while keeping the benefit of interactive and coherent dashboards.

Image — asset pipeline pending  
Rich Filter Simple Counter gadget configuration panel with working query settings in Rich Filters for Jira Dashboards.

## Totals in Rich Filter Results Views

The [views](/cms_trial/space/RFCDOC/783941729/Configure+views/) displayed by the [Rich Filter Results](/cms_trial/space/RFCDOC/783941759/The+Rich+Filter+Results+Gadget/) gadgets can now be configured to optionally show a row with the totals. The total values are computed and displayed for the columns corresponding to numeric and time-tracking fields and to [custom values](/cms_trial/space/RFCDOC/783942033/Configure+custom+values/).

This feature provides an easy and convenient way to access aggregated issue data directly in the Rich Filter Results gadgets.

Image — asset pipeline pending  
Rich Filter Results gadget with totals row showing aggregated issue data at the bottom of the table.