# Dark theme

Sometimes you need to work with your dashboards in the evenings, and a white glowing dashboard is hard to look at after many hours in front of the screen. Rich Filters for Jira Dashboards lets you switch to Jira's dark theme, so every gadget, filter, and chart stays legible in the dark as in the light.

Image — asset pipeline pending  
Rich Filters for Jira Dashboards dashboard displayed in dark theme mode.

## Prerequisites

- Access to a Jira instance with the [Rich Filters for Jira Dashboards](https://marketplace.atlassian.com/apps/1214789/rich-filters-for-jira-dashboards?hosting=cloud&tab=overview) app installed.
- A dashboard already configured with one or more rich filter gadgets (see [Get started with Rich Filters for Jira Dashboards](/cms_trial/space/RFCDOC/783942462/Get+started+with+Rich+Filters+for+Jira+Dashboards+for+Cloud/) if you don't have one yet).

## Let rich filters follow your Jira dark theme

Rich filter gadgets don't have their own theme toggle; they simply follow the appearance setting you've already chosen in Jira. That means switching to dark mode shows the same dashboard, filters, and data, just rendered with a dark palette.

1. In Jira, click your profile avatar in the top-right corner.

   Image — asset pipeline pending  
   Jira profile avatar menu in top-right corner for accessing dark theme settings.
2. Click **Theme** and select **the Dark** option (or **Match browser** if you want it to follow your OS).
3. Open any dashboard containing rich filter gadgets. They all pick up the new theme immediately.  
   If you present dashboards on a shared screen or projector, try switching back and forth between light and dark to see which is easier to read for your room's lighting.

## Rich filter gadgets follow your Jira theme automatically

Below are examples of rich filter gadgets rendered in the dark theme.

- **Rich Filter Controller gadget**: You can see filters (for example, *Assigned to me*, Status: *In Progress*, Priority: *High*) keep their assigned colors adjusted to the dark theme.

  Image — asset pipeline pending  
  Rich Filter Controller gadget in a dark mode

- **Rich Filter Results gadget**: displays an issue list with issue-type icons, priority header colors, status tags, and row highlighting, all of which have been adapted to the dark theme.

  Image — asset pipeline pending  
  Rich Filter Results gadget in a dark theme

- **Rich Filter Issue Activity Stream gadget**: displays a chronological feed of recent activity (comments, status changes, etc.), with readable timestamps and activity icons in the dark theme.

  Image — asset pipeline pending  
  Rich Filter Issue Activity Stream gadget
- **Rich Filter Smart Counter gadget** - displays issues resolved by teams, with each team labeled in a selected color.

  Image — asset pipeline pending  
  Rich Filter Smart Counter gadget displaying team issues with color-labeled team names.

- **Rich Filter Simple Gauges gadget** - displays gauges representing custom ratios as percentage-based visual indicators, each gauge labeled in a selected color.

  Image — asset pipeline pending  
  Rich Filter Simple Gauges gadget with percentage-based visual indicators labeled by color.

- **Rich Filter Two Dimensional Statistics gadget**: clustered bar chart of Story Points by Assignee, displaying color-labeled Priorities.

  Image — asset pipeline pending  
  Rich Filter Two Dimensional Statistics clustered bar chart showing Story Points by Assignee with Priorities.

- **Rich Filter Flexi Charts gadget**: *Donut chart* of Story Points by Priority displays different priority levels that are easily distinguishable with color adjusted to the dark theme.

  Image — asset pipeline pending  
  Rich filter Flexi Charts gadget in a dark theme

- **Rich Filter Time Series Chart gadget**: *Time series* presenting cumulative trend of average resolution time. The trend lines and thresholds stay readable and match the same dark theme.

  Image — asset pipeline pending  
  Rich Filter Time Series Chart showing cumulative trend of average resolution time with dark theme styling.

## Rich filters configuration

When you need to configure your rich filter, the dark theme is

Image — asset pipeline pending  
Rich filters configuration

## Rich filter features referenced in this article

- [Rich Filter Controller gadget](/cms_trial/space/RFCDOC/783941745/The+Rich+Filter+Controller+Gadget/) for quick filters that keep their color-coding in dark mode.
- [Rich Filter Results gadget](/cms_trial/space/RFCDOC/783941759/The+Rich+Filter+Results+Gadget/) for issue lists with status colors and the **Open issue** dialog.
- Rich Filter Charts & Stats gadgets for burndown charts, gauges, and single-value stats with dark-mode-aware color contrast.
- [Rich Filter Text Panel gadget](/cms_trial/space/RFCDOC/783942398/The+Rich+Filter+Text+Panel+Gadget/) for checklists, links, and expandable notes.