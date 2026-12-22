# Display dependencies

## Introduction

Adjust dependency settings at the top to modify the view. Click the **Browse dependencies** to expand the Infobar panel with dependencies.

Image — asset pipeline pending  
gantt-dependencies-menu.png

## Display dependencies

### Expanded

Dependencies are displayed as arrows:

| **Link** | **Arrow** |
| --- | --- |
| Non ASAP | Blue arrow:  Image — asset pipeline pending Screenshot of the line for non-asap dependencies. |
| ASAP | Grey arrow:  Image — asset pipeline pending Screenshot of the line for asap dependencies. |
| Soft dependency | Grey dotted arrow:  Image — asset pipeline pending Screenshot of the line for soft dependencies. |
| Out-of-view  dependencies | Image — asset pipeline pending Screenshot of the line for out-of-view dependencies. |
| Highlighted dependency | A dependency arrow is **in bold** when you highlight a dependency or task on the task tree to which the dependency applies.  Image — asset pipeline pending image-20240730-095137.png |
| Not highlighted dependency | A dependency arrow's color is subdued when a task associated with the dependency is not highlighted.  Image — asset pipeline pending image-20240730-095429.png |

To see the outgoing dependencies list, click on a dot.

Image — asset pipeline pending  
Screenshot of the outgoing dependencies list in the Gantt module of BigPicture.

To see the incoming dependencies list, click on a dot.

Image — asset pipeline pending  
Screenshot of the incoming dependencies list in the Gantt module of BigPicture.

#### Broken dependencies

If a strong dependency cannot be fulfilled because of other scheduling rules, it is displayed as an orange arrow (soft dependencies don't have a scheduling impact; therefore, they cannot be broken).

For example, a task can be done manually or in locked scheduling mode.

Image — asset pipeline pending  
broken-dependency-example.png

#### The number of dependencies exceeds the module capability

If the number of dependencies is too high to handle visually, they won't be shown as arrows.

### Collapsed

If a task has any dependencies, they are indicated as a number in a dot.

Image — asset pipeline pending  
Screenshot of collapsed dependencies in the Gantt module.

To view dependency information, click on a dot.

- **Incoming dependencies** - the task is a target (endpoint) of dependencies. The source tasks (starting points of the dependencies) are listed.
- **Outgoing dependencies**- the task is a source (starting point) of outgoing dependencies. The target tasks (the endpoints of the dependencies) are listed.

### Task details - list of dependencies

In the task details dialogue, you can see the full list of outgoing and incoming dependencies.

Click on a task on the Gantt chart to open the task details dialogue. The dialogue box can be expanded:

Image — asset pipeline pending  
Screenshot of the task details dialog in the Gantt module of BigPicture.

### Infobar

You can view the full dependency list in the [Infobar](/cms_trial/space/SPM/1918799264/Infobar+(Gantt)/).

Image — asset pipeline pending  
Screenshot of all dependencies in the Infobar panel of the Gantt module.

## Dependencies and task dates

When many tasks are linked by dependencies, and one of the tasks loses both dates (start and end dates), **dependencies are saved**. The arrow between tasks will temporarily disappear, but you can still check the dependency by switching to the **Collapsed** display and clicking on a number in a dot next to the task.

Image — asset pipeline pending  
Screenshot of an example for a collapsed dependency on the Gantt chart.

The arrow between tasks will appear once you assign at least one date to the task.

Image — asset pipeline pending  
Screenshot of an example for a collapsed dependency with no end date on the Gantt chart.

## Out-of-view dependencies

Out-of-view dependencies can't be displayed on the Gantt chart.

|  |  |
| --- | --- |
| A source or target task is in the scope of another box | Only one task is visible on the Gantt chart, while the other one is in a different box. As a result, dependency cannot be visualized.  The out-of-view status is indicated by:   - Crossed-eye icon in the Infobar.  Image — asset pipeline pending image-20240924-093858.png  - Crossed-eye icon in the task details dialog box under the **Inward** or **Outward dependencies**.   Image — asset pipeline pending Out-of-view dependency indicated in the task details dialog box.   - Grayed out **Focus on the source/ target**option. A source or target task is in the scope of another box. As a result, it cannot be visualized on the Gantt timeline in the current box.   Image — asset pipeline pending A grayed out Focus on the source option in the Gantt iInfobar. |
| A source or target task is not visible because of active filters | Only one task is visible, while the other task is hidden because of active filters.  As a result, dependency cannot be visualized.  The out-of-view status is indicated by:   - Crossed-eye icon in the Infobar.  Image — asset pipeline pending image-20240924-093858.png  - Grayed out **Focus on the source/ target**option. A source or target task is in the scope of another box. As a result, it cannot be visualized on the Gantt timeline in the current box. |