# How to make user-defined column styles persist - Cloud

This page provides an example to enforce user-defined styles in columns. For this example, let's consider the [Monthly Temperatures Table](https://appfire.atlassian.net/wiki/spaces/TBL/pages/74812593), for which you want to set background colors and borders of various columns and auto-number all the rows.

### Select this macro

|  |  |
| --- | --- |
| **Macro name** | *Table Plus* |
| **Macro syntax (Old editor)** | *{table-plus}* |
| **Macro syntax (New editor - case insensitive)** | */Table Plus* |

### Define these parameters/values

|  |  |
| --- | --- |
| ***Auto number on each row*** | On |
| ***Column styles***  (Comma separated styles) | *border:5px solid #c1c7d0;background:lightgrey;padding:15px, background:lightgreen;color:red;font-size: 160%, background:lightyellow;border: 3px dotted green, 2* |
| ***Apply Column styles to data column cells*** | On |

### Parameters set in the macro editor

Image — asset pipeline pending  
Advanced Tables Table Plus macro settings for column styles

Image — asset pipeline pending  
Specify the column Styles

### Example result

When the *Apply Column styles to data column cells* is disabled, certain styles like padding and text color are not applied due to the existing default Confluence styles as shown:

Image — asset pipeline pending  
Advanced Tables table before userdefined column styles

When the *Apply Column styles to data column cells* is enabled, the table is displayed with all the specified styles after overriding the default Confluence styles as shown:

Image — asset pipeline pending  
Advanced Tables table after userdefined column styles persist