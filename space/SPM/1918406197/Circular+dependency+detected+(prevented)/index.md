# Circular dependency detected (prevented)

If you can see this message, a circular dependency would exist if the shift action defined by structure builders were performed.

Image — asset pipeline pending  
contentId-1918406197

## Why do I see this message?

[Task structure](/cms_trial/space/SPM/1918667217/Manage+task+structure/) rules conflict.

Rules with an opposite effect have been created (in two different Boxes that share at least part of their scope). Those rules are trying to produce contradictory results:

Image — asset pipeline pending  
contentId-1918406197

## How to fix the issue?

Changes to the WBS structure haven't been applied because of the conflict. To fix the issue:

- Correct the task structure rules in one of the affected Boxes
- or change the task details to ensure all Box rules can be applied at the same time

**Once the issue has been addressed, clear the warning log and trigger a data re-sync.**

## Case 1 - Inverse vs. normal use of link-based structure builders

Any "link-based" structure builders can lead to this situation because they have the "inverse" option.

Image — asset pipeline pending  
image2022-3-11\_8-19-55.png

The app can't fulfill the setup when:

- Tasks are in two separate Boxes (Boxes share at least part of their scope)

  Image — asset pipeline pending  
  contentId-1918406197
- "link-based" structure builders have been used to create a WBS structure (in one Box, the "inverse" checkbox has been selected; in the other one, it's empty).

  Image — asset pipeline pending  
  contentId-1918406197

Those rules have the opposite effect. They would produce contradictory results:

Image — asset pipeline pending  
image2022-3-11\_8-15-33.png

In the example, the "Relates" link type has been used:

- Normal links:

  Image — asset pipeline pending  
  contentId-1918406197
- Inverted links:

  Image — asset pipeline pending  
  contentId-1918406197

## Case 2 - structure builders in the opposite order

Different order of structure builders in two Boxes (with the same scope).

Image — asset pipeline pending  
contentId-1918406197

The two Boxes share at least part of their scope:

Image — asset pipeline pending  
image2022-3-11\_7-39-54.png

Those rules would try to create an opposite parent-child relationship in those Boxes (both can't be true simultaneously).