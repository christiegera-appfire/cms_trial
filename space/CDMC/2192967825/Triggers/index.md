# Triggers

## Overview

A **workflow trigger** adds flexibility and automation to your documentation process. When triggered, it can automatically perform one or more actions, such as changing the state, completing an approval, sending a custom email, or removing Confluence page restrictions.

### **Examples of workflow triggers:**

- **Send a notification** when a page is submitted for review.
- **Change the page state** automatically when it's edited.
- **Assign reviewers** when a page enters a specific state.
- **Add a label or comment** when a transition occurs.

Triggers can be configured to:

- Listen for **when** a single workflow `event` occurs
- Check **if** the required `conditions` are met for the event
- If met, **then** undertake one or more `actions`

## Trigger elements

Workflow triggers consist of the following elements:

[Trigger events](/cms_trial/space/CDMC/2193950329/Trigger+events/)

[Trigger conditions](/cms_trial/space/CDMC/2193852785/Trigger+conditions/)

[Trigger actions](/cms_trial/space/CDMC/2192870598/Trigger+actions/)

## Adding a trigger to a workflow

A space administrator can add one or more workflow triggers to a custom workflow using either the [visual editor](/cms_trial/space/CDMC/2193162438/Visual+builder+editor/) or the [code editor](/cms_trial/space/CDMC/2192837873/JSON+code+editor/).

- Use the **Add trigger** dialog box in the visual editor.

Image — asset pipeline pending  
image-20260625-144910.png

The event and condition are chosen from a drop-down list of available options.

You can then include one or more **Actions** for the trigger using the **Add Action** option, such as the **Set Message** action.

Image — asset pipeline pending  
image-20260625-145046.png

The added trigger is automatically updated in the [code editor](/cms_trial/space/CDMC/2192837873/JSON+code+editor/).

Image — asset pipeline pending  
Comala code editor with saved trigger configuration

You can also add a workflow trigger in the code editor, which includes a JSON schema to help you.

Image — asset pipeline pending  
Comala code editor JSON schema help for trigger events

You can toggle between the code editor and the visual editor. Changes made in one editor are automatically updated in the other editor.

The workflow triggers added to a workflow are listed in the visual builder.

Image — asset pipeline pending  
image-20260625-145231.png