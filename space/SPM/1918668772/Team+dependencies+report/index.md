# Team dependencies report

The Team Dependencies report maps critical cross-team relationships and task linkages to provide a transparent view of collaborative delivery pathways.

By visualizing how tasks owned by different teams block or enable one another, this report empowers program managers and scrum masters to align schedules, resolve bottlenecks, and ensure smooth cross-functional coordination.

The Team Dependencies report is in the form of a matrix and presents the names of projects or iterations that:

- are assigned to a given program or project,
- have at least one incoming or outgoing dependency (the source and target tasks cannot be in Done status).

Image — asset pipeline pending  
team-dependencies.png

The intersection of the matrix's rows and columns shows the number of cross-team dependencies in the entire project (including iterations).

More dependencies shift the color from green to yellow to red.

If a team is not allocated to a box or has no dependencies, it will not appear in the report.

If there are no cross-team dependencies between boxes, the report will present no data.

**Team Dependencies vs. Dependencies report**

- The Team Dependencies report displays parent-child dependencies (marked as CP).
- The Team Dependencies report does not show dependencies between tasks within the same team.

When you click the report field, you will see detailed information about each dependency (grouped by inbound and outbound dependencies).

Image — asset pipeline pending  
team-dependencies-team.png

The report presents soft dependencies (S) and strong dependencies (SE, EE, ES, SS).

The digits between the team names indicate the number of dependencies.

Image — asset pipeline pending  
team-dependencies-end-to-start.png

Task status is abbreviated to **T** (To Do) and **I** (In Progress).

Image — asset pipeline pending  
to-do-status.png

## Report configuration

In the report configuration, you can edit the report name and hide dependencies that connect tasks assigned to members within the same team.

Image — asset pipeline pending  
Team dependencies report configuration modal.

## Export

Requires [BigTemplate](https://appfire.atlassian.net/wiki/spaces/BTc) app.

You can export information about an individual cell in the XLSX format.

Image — asset pipeline pending  
team-dependencies-export.png

The file is a flat list (items are grouped by team). The following information on both the source and target tasks of a dependency:

- team name
- task key
- task status
- summary
- dependency type

Image — asset pipeline pending  
team-name-excel.png