# Dependencies vs milestones

## Dependencies vs milestones

Dependencies are adjusted to account for a milestone being a point in time (Start date and End date on the same day). Milestones don't artificially make the path between linked tasks longer.

### Dependencies leading to milestones

When a milestone is a target of a dependency:

| **Task to milestone OR**  **Milestone to milestone** | **non-ASAP** | **ASAP** |
| --- | --- | --- |
| End → start | **Milestone date >= Task End Date** | **Milestone date = Task End Date** |
| End → end | regular dependency behavior | regular dependency behavior |
| Start → end | **Milestone date <= Task Start Date** | **Milestone date = Task Start Date** |
| Start → start | regular dependency behavior | regular dependency behavior |

**End to start** dependencies are adjusted to account for a milestone being a point in time (milestones have only one date).

When a milestone is a target:

- ASAP - the milestone date has to be the same as the source end date
- non-ASAP - the milestone date has to be the same or later than the source end date

Image — asset pipeline pending  
contentId-1918537271

Image — asset pipeline pending  
contentId-1918537271

**Start to end** dependencies are adjusted to account for a milestone being a point in time (milestones have only one date).

When a milestone is a target:

- ASAP - the milestone date has to be the same as the source start date
- non-ASAP - the milestone date has to be the same or later than the source start date

Image — asset pipeline pending  
contentId-1918537271

Image — asset pipeline pending  
contentId-1918537271

**End to end** dependencies behave normally.

Image — asset pipeline pending  
contentId-1918537271

**Start to start** dependencies behave normally.

Image — asset pipeline pending  
contentId-1918537271

### Dependencies from milestone to task

Dependencies from milestones to tasks behave normally (same as task → task dependencies).