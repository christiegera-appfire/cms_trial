# Dependencies report

## About the Dependencies report

The Dependencies report gives you a quick overview of existing dependencies in your projects. The Dependencies report is in the form of a matrix and presents the names of projects or iterations that:

- are assigned to a current program or project,
- have at least one incoming or outgoing dependency (the source and target tasks cannot be in Done status).

Image — asset pipeline pending  
Dependencies square

The intersection of the matrix's rows and columns shows the number of dependencies between projects and their iterations from lower levels (PI Iterations, Sprints, etc.).

As dependencies increase, the color changes from green to yellow to red.

If there are no dependencies between projects/iterations, the report will present no data.

**Dependencies report vs. Team Dependencies report**

- The Dependencies report does not display parent-child dependencies.
- The Dependencies report displays dependencies inside a project or iteration.

When you click the report field, you will see detailed information about each dependency (divided into projects or iterations between which they occur).

Image — asset pipeline pending  
Dependencies square highlighted green

Image — asset pipeline pending  
Dependencies window

The report presents soft dependencies (marked as S) or strong dependencies (marked as SE, EE, ES, SS).

The digits between iterations indicate the number of dependencies.

Image — asset pipeline pending  
Soft dependency

Task status is abbreviated to **T** (To Do) and **I** (In Progress).

Image — asset pipeline pending  
In progress status

## Report configuration

In the report configuration, you can edit the report name and hide dependencies that connect tasks from the same Jira space or iteration.

Image — asset pipeline pending  
Dependencies report configuration modal.

#### Hide/show the same box dependencies

The cross-team dependencies report can show dependencies on the diagonal (only soft/strong links; it does not show child-parent relationships within the same team).

This functionality is turned off by default. It can be turned on/off in the report configuration panel (the **Hide dependencies for the same space or iteration** checkbox is selected by default).

Diagonal cells on the matrix won't contain any information (the information is hidden).

Image — asset pipeline pending  
Dependencies window, empty cells

Otherwise, those cells contain information on dependencies within a single box.

Image — asset pipeline pending  
dependencies-single-box.png

**Multi-level box structure**

Image — asset pipeline pending  
Box tree

When you create a report in the parent program box, the matrix is based on Program Increments (direct lower level). Iterations are nested under Program Increments.

When you clear the **Hide dependencies for the same space or iteration** option, the report will show dependencies within a Program Increment and its Iteration child boxes.

Image — asset pipeline pending  
Dependencies, iterations

## Export

Requires [BigTemplate](https://appfire.atlassian.net/wiki/spaces/BTc) app.

You can export information on an individual cell to an XLSX format.

Image — asset pipeline pending  
Dependencies squares

The file is a flat list (items are not grouped per box). The following information on both the source and target tasks of a dependency:

- Box name
- task key
- task status
- summary
- dependency type

Image — asset pipeline pending  
Dependencies in MS Excel