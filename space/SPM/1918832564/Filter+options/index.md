# Filter options

## Filter options (tasks)

The table below presents the filter options and their availability in modules.

Image — asset pipeline pending  
Screenshot of the filter options available when using filters in the Gantt module.

| **Module** | **Show BigPicture tasks when using Jira filters** | **Show all children tasks in results** | **Hide parent tasks in the results** | **Apply active filters to all modules** |
| --- | --- | --- | --- | --- |
| Gantt | ✅ | ✅ | ✅ | ✅ |
| Scope | ✅ | ✅ | ✅ | ✅ |
| Board | ✖️ | ✖️ | ✅ | ✅ |
| Objectives | n/a | n/a | n/a | n/a |
| Resources | ✅ | ✖️ | ✅ | ✅ |
| Teams | n/a | n/a | n/a | n/a |
| Risks | ✖️ | ✖️ | ✖️ | ✅ |
| Calendar | ✖️ | ✖️ | ✖️ | ✅ |
| Reports | n/a | n/a | n/a | n/a |

### Show BigPicture tasks when using Jira filters

When the **Show BigPicture tasks when using Jira filters** option is selected, all BigPicture tasks are displayed, even those that don't match the filter criteria.

### Show all children tasks in results

When this checkbox is checked, the filtered tasks (those that meet the filtering criteria) are displayed along with their child tasks and any lower-level tasks (that do not meet the filtering criteria).

Image — asset pipeline pending  
Video presenting hoe to use the Show all children tasks in result filter option in the Gantt module.

### Hide parent tasks in the results

When parent tasks are **NOT** hidden, the results contain:

- the tasks that match the search conditions
- greyed out parent tasks of the matches

Image — asset pipeline pending  
Screenshot of using the search box when the Hide parent tasks in results option is disabled.

When you select the **Hide parent tasks in results** checkbox, the parent tasks (greyed-out) are **NOT** displayed.

Image — asset pipeline pending  
Screenshot of using the search box when the Hide parent tasks in results option is enabled.

**Note**: Task tree structure changes (move up, move down, indent, outdent, drag-and-drop) are unavailable when the **Hide parent tasks in results** checkbox is selected.

### Apply active filters to all modules

Filters apply to the module you are in. Use this option to apply all the current filters to all available modules.

**Note:** The **Apply active filters to all modules** option applies the filters to all the modules, even those for which these filters can **NOT** be used directly. For example, dates can be applied in the Gantt module but not in the Scope module.

Filters are applied by module; therefore, there are two ways of clearing them once they have been used to all modules by the **Apply active filters to all modules** option:

- Clear all active filters in each module
- Clear all active filters in the current module, and use **Apply active filters to all modules** to clear the filters across all other modules.

### Clear all active filters

This option clears all active filters in the current module.

## Filter options (boxes)

In the Overview module, the following **FILTER OPTIONS** are available:

Image — asset pipeline pending  
Screenshot of the Filter options in the Overview module.

### Hide parent boxes in results

Availability:

- Hierarchy mode ✅
- Timeline mode ✅
- Kanban mode ✖️

When parent boxes are **NOT** hidden, the results contain:

- boxes that match the search conditions
- greyed out parent boxes of the matches

Image — asset pipeline pending  
Screenshot of using the serach box when the Hide parent boxes in results option in disabled in the Overview module.

When you select the **Hide parent boxes in results** checkbox, the parent boxes (greyed-out) are **NOT** displayed.

Image — asset pipeline pending  
Screenshot of using the serach box when the Hide parent boxes in results option in enabled in the Overview module.

### Clear all active filters

This option clears all active filters in a current module.