# BigPicture widget on Jira space screen

The App widget provides direct access to the app from a Jira space screen.

![Screenshot of the BigPicture widget from the Jira space context.](/cms_trial/assets/4398625c-034a-4def-b5ec-af3487d65809.png)

## Preconditions

Creating a matching box is allowed when a user meets the combination of the two permission conditions:

- The user must have permission to create boxes under the root box in BigPicture (App Admin or sub-box creator).
- The user is a Jira admin or Jira project admin.

You can use BigPicture directly from the Jira project screen when the relationship between a box and a Jira project is simple - the scope of a box is the exact match to a project, and only the project (no other filters, boards, or projects are in scope. The **Narrow down** option is allowed.

When the **own** scope box is a perfect match, child boxes with **sub-scope** can also be managed directly from Jira.

Boxes that do not meet the preconditions (aren't a match for a project) are not shown in the box switcher (unless they are sub-boxes of a matching box).

## Access existing boxes

To access existing boxes:

1. Go to a Jira space page.
2. Click the BigPicture icon (**BigPicture App entry**) under **More**.
3. The App view will be displayed if a matching box is found.

A Jira space, or even part of the space, can be in more than one box. Only the simple 1:1 matches are detected; therefore, if some tasks are in a box with a more complex scope definition, you may not be aware of this fact.

A simple match will be shown. When no simple direct matches are found, you are presented with a screen to create a box.

![Acessing app widget in Jira.](/cms_trial/assets/7900a01c-e820-4288-9f3c-7b4e23ad1675.png)

### Context

The Box switcher is at the top. It lets you navigate the box structure, including sub-boxes.

![Box switcher in thr app widget.](/cms_trial/assets/f108d970-de4e-4910-95ae-ad537a152916.png)

### Modules and operations

You can access the full module directly from a Jira space page. Use the module dropdown to switch between modules.

![Modules menu in the App widget in Jira.](/cms_trial/assets/bf48bd60-3e43-4f91-8ced-9b4e73d789a3.png)

## Create a box

To create a box, you must have sufficient permissions within the App.

If a perfect match box already exists, you won't be allowed to create one.

If no perfect match box has been detected for a project, you are given the possibility to create it:

- New box name = project name.
- Nested directly under the home (root) box in the App (you can later move it if needed).

![App widget displays a screen where a user can create a matching box.](/cms_trial/assets/e65dbbcc-ae25-43bc-a39e-b2e88a2ac9c0.png)

Select a box type - available options depend on your box type setup. Only own scope boxes can be selected.

When you click a box type, you will see the list of modules that will be automatically active (module settings can be changed after a box has been created).

Click **Start working**to create a perfect match box.

The box is ready. You can create timeboxes to subdivide the scope further and change the box configuration to best suit your needs.

### Conditions

Requirements for box types used to create a matching box in the context of a Jira space:

- **Own scope box** - The sub-scope and the none-scope boxes can't be created using this method.
- It can be created under the root (parent box set as root) - **Box type settings** > **General** > **Basics** related to **parent types** have to allow for a **main** box type to be a parent.
- Sequentiality is set as **overlapping allowed**.

## Go to BigPicture

To go to BigPicture:

1. Click the BigPicture icon at the top left to be taken to the app. You will be taken to the Home box.

   ![BigPicture logo in the app widget.](/cms_trial/assets/7d03516a-3188-45d8-9316-e53cf17048e6.png)
2. Use the box switcher to go directly to a selected box; right-click a box name link and open it in a new browser tab.

## Troubleshooting

### A new box can't be created

If you want to create a box using a particular box type and can't find it on the list of available options, box type settings don't meet one or more of the conditions outlined above.

### Missing permissions

Make sure to verify the app and box permissions and roles.