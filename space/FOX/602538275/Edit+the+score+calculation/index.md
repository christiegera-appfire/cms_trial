# Edit the score calculation

If the scoring calculation needs improvement, you can tweak the score formula or create a completely new one. You can use simple math operators such as \* - + ( ), numbers, and metrics.

## Basic formula edit

From the Project menu, navigate to the *Priorities* tab.

1. Click **Customize** in the top-right corner.

Image — asset pipeline pending  
Foxly Priorities tab with Customize button to access score calculation settings.

1. Click in the **Score formula** field and use the `Delete`key to remove the metrics or operators, and *type* to add new ones.
2. You can click metrics and operators to change them.
3. Click **Save changes** to save your new formula.

Image — asset pipeline pending  
Foxly Edit template dialog showing Score formula field and Save changes button.

## Advanced Formula edit

If you want more flexibility when editing the Scoring formula, then you can use **Advanced edit mode**.

1. In the *Edit template* modal, click **Switch to advanced mode** under the **Score formula**.
2. Type in the field to edit it.
3. Click **Save changes** to save your new formula.

Metrics in **Advanced edit mode** need to be wrapped in the braces (curly brackets). Example: {{Reach}}

Image — asset pipeline pending  
Foxly Edit template in Advanced mode with example metric formula using curly brackets.

If you’re using the prioritization template whose formula you’re editing, then you have the option to apply changes to all projects or create a completely new template and apply changes only to the project you’re currently in.