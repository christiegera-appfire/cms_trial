# Work items from Jira elements and actions

## Work items from Jira elements

### Scope of the context box

The scope of the box you're configuring can be managed at the top part of the page.

If the box you're configuring has scope set to **Own**, you can modify the scope definition details at the top of the page.

Image — asset pipeline pending  
Screenshot of the Work items from Jira page.

If the box you're configuring has scope set to **Sub-scope**, you can modify the synchronization rules.

Image — asset pipeline pending  
Scope definition page of the Sub-scope type of the box scope.

### Scope of the sub-boxes

Scope information of boxes nested under the box you are currently configuring can be found at the bottom part of the page:

Image — asset pipeline pending  
work-items.png

Depending on the scope type of a child box, you will see:

When a child box is set to be a **Sub-scope,** you will see synchronization rules:

Image — asset pipeline pending  
sub-scope.png

You will be informed when a child box has its **Own** scope. The link in the message will take you directly to the configuration page for the relevant box scope.

Image — asset pipeline pending  
work-items-own.png

When a child box functions as a portfolio and has a scope set to **None**, you will see the following message:

Image — asset pipeline pending  
work-items-none-3.png

### Switch between levels of child boxes

Use the arrows to switch between viewing the level of children and grandchildren of a given box.

Image — asset pipeline pending  
navigation-arrows.png

Image — asset pipeline pending  
navigation-arrows-2.png

### Basic info and status of child boxes

You can check basic information about a sub-box and change its status directly from the scope configuration page of a box.

Image — asset pipeline pending  
basic-info-on-tasks.png

[unmapped inline: placeholder]

### Manually added tasks

This option displays tasks that exist in the box but were not included by the automatic rules outlined in the previous section. This task might have been added manually, or they are present here unintentionally. If you would rather keep in the box only tasks chosen by automatic rules, you can:

- Move the tasks from this section to the right project (chosen in the previous section)
- Modify the automatic rules in the previous section to also include the tasks from the manually added task
- Click the X next to a specific task to exclude it from the scope.

## Save the scope

The App validates the scope. Saving the scope fails if errors occur.

If you define the scope correctly (all tasks exist, and the filters are not corrupted), the total number of tasks will be displayed.

You will not be able to save the scope if one of the following occurs:

- At least one item in the scope definition is incorrect or doesn't exist (for example, JQL Query is incorrect, Scope Owner doesn't exist, added Project doesn't exist, etc)
- Private filters are used - the App doesn’t detect private filters.
- The total number of tasks exceeds the task limit set for boxes.

## Update the scope

When you update the scope definition, the synchronization will be performed in the background. You can track the progress once you click the box icon in the top left corner.

Image — asset pipeline pending  
Scope synchronization animation.

The synchronization status is displayed in detail in a new window, where you can see the synchronization status in detail. To implement changes, click **Manage scope definition**.

Once you save changes, the synchronization stops and starts again from the beginning for the new scope.

Image — asset pipeline pending  
Scope synchronization details and progress.

## Duplicated tasks

When a task is added manually and updated to fit the filter described in the Automatic rules section, it will be classified as a duplicate (alternatively, when the automatic rules are updated and the manually added task now fits the filtering criteria).

## Scope misconfiguration errors and warnings

See the [Scope misconfiguration errors and warnings](/cms_trial/space/SPM/1918764606/Scope+misconfiguration+errors+and+warnings/) page for more information.