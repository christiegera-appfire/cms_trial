# Capacity planning (Board module)

## About capacity planning in the Board module

In this view, you can set the capacity for both the team members and the team. Team capacity can be calculated automatically based on the members' capacities.

Team capacity is mostly used during commitment-driven sprint planning. Team capacity serves as the basis on which the team can decide how many backlog items they can tackle in the course of a sprint. You can set the capacity for the entire team upfront or calculate it based on each team member's individual capacity. At the iteration level, you can overwrite individual team members' capacities or overwrite the entire team capacity directly.

Team capacity becomes visible after turning on the [Aggregation](/cms_trial/space/SPM/1918666880/Aggregations/) functionality:

- In each timebox
- In each team's individual timebox

## Security

Only the **Box Admin** and **Editor** have full access to the capacity planning feature of the Board module. A **Box viewer** has read-only access to the panel.

## Capacity planning panel

Click **Board** > **Capacity planning**.

Image — asset pipeline pending  
Screenshot of the Capacity planning panel in the Board module.

## Default capacity

Initial capacity values are calculated based on the availability of particular resources and include the sum of working days from the workload plan in a given timebox (e.g. Iteration), non-working days as defined in the holiday plan, and days off as set in Administration > Resources.

Capacity can be quantified as story points or man-days. Let's assume an iteration lasts 10 working days (two weeks), and the team consists of 3 members. The number of man-days in this iteration is 3 x 10 = 30. If, for example, this iteration includes 2 days off per team member as defined in the holiday plan, the number of available man-days will be adjusted accordingly: 30 - 3x2 = 24. If one team member is taking 3 extra days off in this time, the team's capacity will be 24 - 3 = 21.

You can only plan capacity at the lower level.

### How is team capacity calculated?

**Team capacity per day (sum of individual capacities of team members per day) multiplied by the duration of a box** (such as an Iteration).

For example, when:

Daily capacity of "Team Alfa" = 3 story points

"Iteration 1.2 = 11 workdays

Planned capacity for Iteration 1.2 = 11x3 = 33 story points

#### To check the daily capacity of a team

Go to the **Resources module** and adjust the view as follows:

1. In the Resources module, go to the **Team** view.
2. Select all teams.
3. Under **Modes**, select **Story points**.
4. Under **View**, check the **Capacity** and **Values on heatmap** options.
5. Set aggregation to **Daily**.
6. The capacity row will display a value for a given day.

## Manually overwrite the values

**Box Editor**and **Box Admin** can overwrite the values.

### Capaci planning panel

**Please note that overwriting the values does not modify** [**the Workload plans**](/cms_trial/space/SPM/1918506352/Workload+plans/)**.**

**Calculations in the Resources module are NOT affected by changes made in this view.**

Even though capacities are automatically calculated based on workload, holiday, and absence plans, you can manually overwrite them.

Once you click on a value, you can change it.

Image — asset pipeline pending  
image-20250225-102701.png

#### Highlight changes

To see which values are the default values (based on workload plans) and which have been manually overwritten, click the **Highlight changes**button.

Image — asset pipeline pending  
Screenshot of the Highlight changes button in the Capacity planning panel in the Board module.

Manually overwritten values are highlighted in orange.

Image — asset pipeline pending  
Screenshot of manually overwritten capacity values in the Board module.

#### Restore base capacity

If you change any value but wish to revert your change to the base number, you can do this by clicking on the orange triangle in the corner. The Capacity calculation based on workload plans/ holiday plans/ absences will be restored.

Image — asset pipeline pending  
Screenshot of restoring base capacity in the Board module.

### Board view

Capacity allocation in Story points can be edited directly in the main Board module view. Go to **View** > **Aggregation**.

Image — asset pipeline pending  
Screenshot of the Board module with the Aggregation option expanded.

The **Edit** button appears when you move the cursor. Enter the new value and click **Save**.

Image — asset pipeline pending  
Screenshot of editing the capacity in the Board module.

#### Limitations

- Values can't be changed for closed boxes.
- Only **Story Points** values can be changed.
- Only **team capacity** can be changed. Box capacity must be edited in the Capacity Planning panel.