# Populate a box with work items from Jira

A defined collection of tasks makes up the box scope. Tasks can be added to the scope manually or automatically synchronized with Jira or connected tools such as Trello.

In **Work items from Jira**, you can specify what range of tasks is included in the scope of a given box (or a sub-box) - those are the tasks you will be able to work on in the App (visualize them on a Gantt chart manage risks, distribute workload, etc.). You can include multiple Jira projects, simultaneously include tasks from different external tools (such as Trello and Jira), or include only some tasks that meet your particular specifications. The flexibility of the setup ensures that a box can be configured to contain exactly the tasks you need to fit your work.

Less frequently used settings have been hidden under **Advanced configuration**.

There are three different scope types (those settings are [adjusted for a box type](/cms_trial/space/SPM/1918766536/Scope+types/)):

- [Own-scope](/cms_trial/space/SPM/1918765868/Own-scope/)
- [Sub-scope](/cms_trial/space/SPM/1918799715/Sub-scope/)
- [None (aggregations only)](/cms_trial/space/SPM/1918537743/None+(aggregations+only)/)

Image — asset pipeline pending  
Screenshot of the Work items from Jira window.

See the video explaining the scope definition.

## Security and access

Keep in mind:

- A box type contains the default settings applicable to multiple boxes (all boxes of a given type). Those settings are adjusted in the BigPicture Administration. See the <https://appfire.atlassian.net/wiki/spaces/DLPDRAFT/pages/2022963779/NEW+Scope+types?force_transition=8029dab3-2973-4917-8212-7611da489c8a> page for more information.
- Box configuration refers to the settings of a single, individual box. They are dependent on the box type settings.

The table presents what you can configure on the box configuration page.

| **Area** | **Security and access** | **What can be configured** |
| --- | --- | --- |
| Box configuration | Box admins, Jira admins, and BigPicture admins can access and manage the box configuration.  There are a few ways to access **Work items from Jira** for an individual box.  Image — asset pipeline pending Screenshot of the Work items from Jira window.  Method 1 - Box configuration  Go to **Box configuration** > **Tasks** > **Work items from Jira**.  Method 2 - Gantt/Scope module  Click **Tasks** > **Add work items from Jira (Scope definition)**.  Image — asset pipeline pending Screenshot of the Add work items from Jira option in the Gantt module.  Method 3 - Risks module  Click **Risks** > **Add work items from Jira (Scope definition)**.  Image — asset pipeline pending Screenshot of the Add work items from Jira option in the Risks module. | For a particular box, you can configure:   - Work items from Jira - Automatic rules - Manually added tasks - Additional task types - Scope of sub-boxes - Timeboxes - New integrations |

The sections on **Work items from Jira** differ depending on the box hierarchy and the scope type (remember that every box type has a scope definition setting). A box with two levels of sub-boxes shows all possible sections.

See the example

For example, a SAFe ART box, with one Program Increment, which contain Iteration sub-box:

Image — asset pipeline pending  
safe-multilevel.png

The tree levels in the box hierarchy are reflected in **Work items from Jira**:

Image — asset pipeline pending  
scope-definition-multilevel.png

As the Program Increment box type has the scope type set to 'Sub-scope,' the box admin cannot define the scope for the sub-box, and the screen shows the Iteration synchronization section only:

## Work items from Jira elements and actions

See the [Work items from Jira elements and actions](/cms_trial/space/SPM/1918766444/Work+items+from+Jira+elements+and+actions/) page for more information.

## Add new integration

See the [Connect Trello](/cms_trial/space/SPM/1918536760/Connect+Trello/) page to learn how to add a new integration from the Scope definition page.