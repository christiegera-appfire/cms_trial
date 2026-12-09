# Track OKRs across modules

**About this page**

This page describes features that are supported **only** in [**BigPicture Advanced**](/cms_trial/space/SPM/3451617346/BigPicture+Standard+vs+Advanced/). These features are not available in BigPicture Standard.

The Gantt and Scope modules list all tasks and display Objectives and Key Results next to the associated tasks. Since both modules are available in all box scope types, including portfolios, you can use them to track the progress of OKRs across the entire company portfolio(s).

With regards to OKRs, in the Gantt and Scope modules, you can:

- Track individual work items that contribute to the completion of the associated KR.
- View and track all the tasks under specific KRs or all the tasks and KRs that belong to a given Objective and/or strategic theme.
- Display all the OKRs and the tasks associated with them as a group on the Gantt timeline (Gantt module).

![Gantt module showing all tasks along with their respective OKRs.](/cms_trial/assets/a8a3576f-4a4d-4496-b972-2a8dc19a1c1a.png)

## Objectives, Key Results, OKR Type columns

In the Gantt and Scope modules, you can add the following columns associated with the OKRs:

- Objectives
- Key Results
- Strategic theme
- OKR Type

### Objectives, Strategic Themes, and Key Results

If you have linked Jira work items to Key Results (KRs), you can have these KRs, strategic themes, and Objectives displayed in the Gantt module by adding the **Objectives**, **Strategic Themes**, and **Key Results** columns.

To add these columns:

1. Activate the **Objectives and Key Results** [column view](/cms_trial/space/SPM/1918404907/Column+views/).

   1. Alternatively, click the **Add or edit columns** (**+**) button and add these columns to your view.

![Screenshot of the Objectives and Key Results column view in the Gantt module.](/cms_trial/assets/d510ab24-72bb-4a52-9cf3-b3c221c43f11.png)

#### Customize the Objectives, Strategic Themes, and Key Results columns

When you add the Objectives, strategic themes, and Key Results columns in the Gantt and Scope modules, you can check their type (Column info) and customize them using the following actions:

![Objective, Key Results columns options.](/cms_trial/assets/dd4ff878-5f3d-4edb-8fa5-15cc5c47b5a0.png)

- Pin
- Resize all columns to fit
- Remove column

#### Open the OKR details dialog

Click the OKR name link in the **Objective/Strategic Theme/Key Result** column to open a dialog box with the OKR details. The dialog resembles the [OKR details side panel](/cms_trial/space/SPM/1918865686/OKR+Details+side+panel/) you can find in the OKR module.

You cannot edit the OKR details directly in the details dialog box. To edit the selected OKR, click the icon in the upper right corner to open the OKR details page in the OKR module.

![Screenshot of the Open the OKR details page button in the Gantt module.](/cms_trial/assets/28c7be60-5734-4cba-8699-dada1eba85a1.png)

#### Show all OKRs the work item is linked to

If the work item is linked to more than one Key Result, a blue counter appears in the Key Results column. Click it to see the list of all the KRs the work item is linked to. If the KRs belong to different parent Objectives and strategic themes, the counter also appears in the Strategic Theme and Objective columns.

![Screenshot of the Show all OKRs button in the Gantt module.](/cms_trial/assets/f63b14f3-5f0f-4aab-83a8-5348e198c6ca.png)

#### Group work items by the Objectives and/or Key Results

When you add the Objective and/or Key Results columns to your active view, you can [group your tasks](/cms_trial/space/SPM/1918830289/Group+tasks/) by them.

Go to **Data** > **Group Tasks** and toggle the column(s) of your choice (you can group tasks by one or multiple columns depending on your needs).

For example, if you group your tasks only by the **Objectives column**, you will have a clear distinction between the individual Objectives and the tasks that are linked to them (along with their respective KRs).

![Screenshot of tasks grouped by objectives in the Gantt module.](/cms_trial/assets/79b5d71f-ed79-4d2c-a49b-a5dd10907c48.png)

The task groups are also displayed on the Gantt timeline.

For example, grouping tasks by the **Key Results** column lets you collect and view all KR-related tasks under their respective KR, making KR tracking much easier.

![Screenshot of tasks grouped by key results in the Gantt module.](/cms_trial/assets/b6315b75-7d1e-4e62-805b-e3fd9970d741.png)

The columns (the grouping factors) act as parents for the tasks under them. You can achieve a similar effect by using the [**Objective & Key Result**](/cms_trial/space/SPM/1918863661/OKRs+as+task+structure+builders/) [structure builder](/cms_trial/space/SPM/1918863661/OKRs+as+task+structure+builders/) template.

### OKR Type

The OKR Type column displays the OKR type next to the [task that is linked to a Key Result](/cms_trial/space/SPM/1918507296/Link+work+items+to+Key+Results/). If the KR has no type assigned but the task is linked to it, the column shows no data.

| **OKR module** |  | **Scope/Gantt module** |
| --- | --- | --- |
| key result with tasks linked below it. the okr type is company. | arrow.jpg | Screenshot of the OKR Type column in the Gantt module. |

#### Customize the OKR type column

When you add the OKR Type column in the Gantt and Scope modules, you can customize it using the following actions:

![OKR type column options.](/cms_trial/assets/9858d17a-ff26-4742-a671-04eb3b409a3e.png)

- Pin
- Sort
- Resize all columns to fit
- Remove column

#### Group work items by the OKR Type

When you add the OKR Type column to your active view, you can [group your tasks](/cms_trial/space/SPM/1918830289/Group+tasks/) by it.

Go to **Data** > **Group Tasks** and toggle the column. You can group your view only by these columns or combine them with other columns (for example, with Objectives, Key Results, and any other column).

## Limitations

The **Objectives**, **Key Results**, and **OKR Type** columns:

- Cannot be [field mapped](/cms_trial/space/SPM/1918700586/Field+mapping/) with any other Jira field.
- Cannot be [edited inline](/cms_trial/space/SPM/1918637324/Inline+edit/). You can edit OKR data only in the OKR module.
- Cannot be [aggregated](/cms_trial/space/SPM/1918636993/Column+data+aggregation+methods/). But you can pin them to keep them always visible in your current view.