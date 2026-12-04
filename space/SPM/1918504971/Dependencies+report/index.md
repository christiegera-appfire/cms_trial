# Dependencies report

## About the Dependencies report

The Dependencies report gives you a quick overview of existing dependencies in your projects. The Dependencies report is in the form of a matrix and presents the names of projects or iterations that:

- are assigned to a current program or project,
- have at least one incoming or outgoing dependency (the source and target tasks cannot be in Done status).

![Dependencies square](/cms_trial/assets/52d39b99-bc19-4954-a480-a4a25635b0ff.png)

The intersection of the matrix's rows and columns shows the number of dependencies between projects and their iterations from lower levels (PI Iterations, Sprints, etc.).

As dependencies increase, the color changes from green to yellow to red.

If there are no dependencies between projects/iterations, the report will present no data.

**Dependencies report vs. Team Dependencies report**

- The Dependencies report does not display parent-child dependencies.
- The Dependencies report displays dependencies inside a project or iteration.

When you click the report field, you will see detailed information about each dependency (divided into projects or iterations between which they occur).

![Dependencies square highlighted green](/cms_trial/assets/08d5e6ef-56d2-45a8-bcfa-c5e6a857038c.png)![Dependencies window](/cms_trial/assets/dc358d60-5645-4a15-8e9b-65af0f36a787.png)

The report presents soft dependencies (marked as S) or strong dependencies (marked as SE, EE, ES, SS).

The digits between iterations indicate the number of dependencies.

![Soft dependency](/cms_trial/assets/e5849bb3-dcbe-40c7-a04b-988f168e8196.png)

Task status is abbreviated to **T** (To Do) and **I** (In Progress).

![In progress status](/cms_trial/assets/349bdddc-04be-4e72-9d3b-ff652d5cf90b.png)

## Report configuration

In the report configuration, you can edit the report name and hide dependencies that connect tasks from the same Jira space or iteration.

![Dependencies report configuration modal.](/cms_trial/assets/3c220eb4-b1c8-42b9-a125-da7fcee69809.png)

#### Hide/show the same box dependencies

The cross-team dependencies report can show dependencies on the diagonal (only soft/strong links; it does not show child-parent relationships within the same team).

This functionality is turned off by default. It can be turned on/off in the report configuration panel (the **Hide dependencies for the same space or iteration** checkbox is selected by default).

Diagonal cells on the matrix won't contain any information (the information is hidden).

![Dependencies window, empty cells](/cms_trial/assets/48fec2d0-1d70-4752-bc12-076396524971.png)

Otherwise, those cells contain information on dependencies within a single box.

![dependencies-single-box.png](/cms_trial/assets/0255425a-a682-4e43-926f-698d526446b7.png)

**Multi-level box structure**

![Box tree](/cms_trial/assets/af86ab44-999a-4a84-a870-c2b60d8a625a.png)

When you create a report in the parent program box, the matrix is based on Program Increments (direct lower level). Iterations are nested under Program Increments.

When you clear the **Hide dependencies for the same space or iteration** option, the report will show dependencies within a Program Increment and its Iteration child boxes.

![Dependencies, iterations](/cms_trial/assets/ffa3d9b7-f6a9-4fc3-9f8b-25ac5aa45dd8.png)

## Export

Requires [BigTemplate](https://appfire.atlassian.net/wiki/spaces/BTc) app.

You can export information on an individual cell to an XLSX format.

![Dependencies squares](/cms_trial/assets/d742badf-c7b3-4366-9fac-c94dc511722e.png)

The file is a flat list (items are not grouped per box). The following information on both the source and target tasks of a dependency:

- Box name
- task key
- task status
- summary
- dependency type

![Dependencies in MS Excel](/cms_trial/assets/082e5c22-8a39-419f-84b3-7fec3332cef1.png)