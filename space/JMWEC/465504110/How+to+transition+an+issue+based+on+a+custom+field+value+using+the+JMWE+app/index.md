# How to transition an issue based on a custom field value using the JMWE app

This article explains how to transition an issue based on a custom field value using <https://appfire.atlassian.net/wiki/spaces/JMWE/pages/462127732> post function.

**Use case**: Based on the custom field, *Question,* with value “Yes” or “No” transition of the current issue happens. If the selected value is *Yes,* the issue shall go to Review status and if the value is selected as *No,* it shall go to Done status.

## Instructions

1. Navigate to the desired workflow transition and add the *Transition Issue* post function.
2. Add the target transition Id of the specific workflow and custom field Id based on your Jira instance.

   Image — asset pipeline pending  
   JMWE for Jira Cloud workflow configuration for custom fieldbased issue transitions
3. Enter the below Condition Execution which will make sure to execute the post function when this condition is true.

   Image — asset pipeline pending  
   JMWE for Jira Cloud custom field value display for transition workflow configuration
4. Add the following post function.

   Image — asset pipeline pending  
   JMWE for Jira Cloud transition configuration showing field valuebased workflow logic
5. **Publish** the workflow and execute the scenario.