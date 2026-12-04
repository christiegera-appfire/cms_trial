# Team dependencies report

The Team Dependencies report maps critical cross-team relationships and task linkages to provide a transparent view of collaborative delivery pathways.

By visualizing how tasks owned by different teams block or enable one another, this report empowers program managers and scrum masters to align schedules, resolve bottlenecks, and ensure smooth cross-functional coordination.

The Team Dependencies report is in the form of a matrix and presents the names of projects or iterations that:

- are assigned to a given program or project,
- have at least one incoming or outgoing dependency (the source and target tasks cannot be in Done status).

![team-dependencies.png](/cms_trial/assets/a9a4b163-95ca-4bbd-b815-8fde32cc28a2.png)

The intersection of the matrix's rows and columns shows the number of cross-team dependencies in the entire project (including iterations).

More dependencies shift the color from green to yellow to red.

If a team is not allocated to a box or has no dependencies, it will not appear in the report.

If there are no cross-team dependencies between boxes, the report will present no data.

**Team Dependencies vs. Dependencies report**

- The Team Dependencies report displays parent-child dependencies (marked as CP).
- The Team Dependencies report does not show dependencies between tasks within the same team.

When you click the report field, you will see detailed information about each dependency (grouped by inbound and outbound dependencies).

![team-dependencies-team.png](/cms_trial/assets/119ee317-a789-4fb3-ba58-454122085bc5.png)

The report presents soft dependencies (S) and strong dependencies (SE, EE, ES, SS).

The digits between the team names indicate the number of dependencies.

![team-dependencies-end-to-start.png](/cms_trial/assets/9bfaabc2-a245-4c05-bea4-a641f8554282.png)

Task status is abbreviated to **T** (To Do) and **I** (In Progress).

![to-do-status.png](/cms_trial/assets/0716effb-1ad2-462c-9d28-4c9b82e932a2.png)

## Report configuration

In the report configuration, you can edit the report name and hide dependencies that connect tasks assigned to members within the same team.

![Team dependencies report configuration modal.](/cms_trial/assets/85bc79b2-5128-458d-978a-430b9f679bca.png)

## Export

Requires [BigTemplate](https://appfire.atlassian.net/wiki/spaces/BTc) app.

You can export information about an individual cell in the XLSX format.

![team-dependencies-export.png](/cms_trial/assets/cba0edb5-df6c-42c0-9d3d-2eaebc0a1bfb.png)

The file is a flat list (items are grouped by team). The following information on both the source and target tasks of a dependency:

- team name
- task key
- task status
- summary
- dependency type

![team-name-excel.png](/cms_trial/assets/f5f12aa6-75a8-4ca6-8c6e-c7b90107874d.png)