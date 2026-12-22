# Teams (Resource management)

## Global teams

You can group individual users into teams, which enables effort-based planning. The concept of teams is used mainly in the Resources, Gantt, and Board modules but since the information about teams can be stored as a label or a custom field, it can also be displayed using the Gantt, Scope, or Risks module by adding it to the Column Views or Card View.

You can create global teams and assign them to multiple Boxes. Once created, you can easily convert them to Box teams that can not be reassigned.

Image — asset pipeline pending  
teams-main.png

### Team configuration

Your Teams are not created automatically unless you synchronize with Tempo or inherit the Team from upper-level Boxes. This means that you need to create Teams in the Root Box first:

The team configuration panel is located on the right.

Image — asset pipeline pending  
teams-creation.png

#### Details tab

Image — asset pipeline pending  
teams-details.png

#### Team name

The team name is used for identifying teams by the App's modules. It is displayed together with the Team code in the Resources, Board, and Roadmap modules to indicate the team's swimlane and in the Team picker's drop-down when configuring Box-level teams.

#### Team code and color

Team code is used for identifying teams by the App's modules and, when synchronized, also the Host and connected platforms. Depending on the [configuration](https://appfire.atlassian.net/wiki/spaces/DLP/pages/297962731), the Team code is stored as the following fields:

- Labels type
- Select list – single choice type
- --none-- (not synchronized)

You can use these fields in your JQL to create a Jira Board dedicated to a specific team or as Quick Filters.

#### Team board link

Link the team to its Jira Board to quickly switch between different views. Based on this link, the App can auto-configure the Sub-Box scope synchronization and create sprints on the selected Jira Agile Board.

#### Members tab

Image — asset pipeline pending  
teams-members.png

#### Add team members

Fill in the fields at the top and click the "+" button to add a team member.

Image — asset pipeline pending  
team-members-adding.png

#### Remove a team member

Image — asset pipeline pending  
delete-member.png

#### Membership period

Your resources can be shared across different teams in the same period of time or can be fully allocated to a single team. This can be set using memberships and the availability of the team members. The capacity of your resource will depend on the current membership.

#### Availability

Calculation of an individual resource's capacity takes into account the availability of the member across all Teams.

Availability impacts capacity based on Workload plans and the number of non-working days. Currently, there is no validation of the availability across different teams, which means that total availability across different teams may exceed 100% (a warning icon appears).

Image — asset pipeline pending  
member-warning.png

An individual's capacity in the Resources module is calculated dynamically and will change depending on the applied Team filter.

#### Edit details of a team member

Click on a team member's name to select them:

You see a list of entries:

Image — asset pipeline pending  
member-memberships.png

Fill in the fields at the top and click the "+" button to add a new membership period.

Use the delete button to remove entries from the list.

#### Boxes involved tab

This tab contains a list of Boxes a team is assigned to:

Image — asset pipeline pending  
boxes-involved.png

### Synchronize with Tempo

For more information, visit the [Tempo integration](/cms_trial/space/SPM/1918504442/Tempo+integration/) page.

You can set automatic synchronization with Tempo and define items to synchronize:

- Individuals
- Workload plans
- Holiday plans
- Skills
- Teams

#### Remove teams synchronized with Tempo

The App allows you to remove teams that are synced with Tempo - you can remove teams from BigPicture that:

- No longer exist in Tempo
- When a synced team is no longer needed (If the item still exists in Tempo, it will be added again during the next sync.)

## Inherited team

Inherited teams are marked with an arrow next to the team name.

Image — asset pipeline pending  
inherited-team.png

## **Global teams in timebox schedules**

The timebox schedule works only with global teams. Once connected, your current box teams will no longer work. Only global teams linked to the timebox schedule will be available. See more on the [Timebox schedules](/cms_trial/space/SPM/1989214530/Timebox+schedules/) page.