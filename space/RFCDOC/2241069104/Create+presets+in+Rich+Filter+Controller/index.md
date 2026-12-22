# Create presets in Rich Filter Controller

By the end of this tutorial, you will be able to create and use custom presets in the *Rich Filter Controller*. These presets allow you to save and quickly apply your most frequently used filter combinations with a single click.

Every dashboard user can now define their own presets in the controller. You can save any combination of quick filters as a preset. Presets appear as toggle buttons at the top of the controller and allow you to apply the corresponding filters with a single click. You can create multiple presets and switch between them easily. The configuration of your presets is saved in the user preferences in Jira. With this feature, every dashboard user can have their own presets available when working with the dashboard on different browsers and computers.

Image — asset pipeline pending  
Screenshot showing the Presets combination in Jira dashboard.

## Before you start

You need to have already created:

1. A rich filter - [Create and access rich filters](/cms_trial/space/RFCDOC/783941927/Create+and+access+rich+filters/)
2. A dashboard with *Rich Filter Controller* and *Rich Filter Results* gadgets - See [Build a simple interactive Jira dashboard](/cms_trial/space/RFCDOC/783941937/Build+a+simple+interactive+Jira+dashboard/).
3. Some static, dynamic, or smart filters are defined and visible in your *Rich Filter Controller*.   
   We have used the dashboard we worked with in [the smart filters tutorial](/cms_trial/space/RFCDOC/783941961/Add+smart+filters+and+smart+columns+to+your+dashboard/).

## Create your first preset

1. Open your dashboard with the defined *Rich Filter Controller*.
2. Click **Menu** (▢) > **Show presets** (▢).

   Image — asset pipeline pending  
   image-20260129-121022.png
3. Configure your filters by applying the quick filters you want to save as a preset. For this example:

   1. Clickthe **Assigned to me** static filter.
   2. From the **Priority** dynamic filter, select **Highest**, **High,** and **Medium** priority.
   3. For the **Status** dynamic filter, select all statuses except for **Closed.**

      Image — asset pipeline pending  
      Screenshot showing the Apply filter combination.
4. Click **Apply**.  
   The dashboard now displays only issues matching your selected criteria.
5. Click **Create preset** to create your first preset.
6. Customize your preset:

   - Label your preset, for example, name it `My items`.
   - Change the display color to help you identify it quickly.

   Image — asset pipeline pending  
   Screenshot showing the Save filter combination.
7. Click **Save** to save your configuration.  
   Your new preset appears as a toggle button at the top of the *Rich Filter Controller*. It is automatically saved in your Jira user preferences, ensuring presets are available every time you access the dashboard.

   Image — asset pipeline pending  
   Screenshot showing the My items preset.
8. Repeat the process above with different filter combinations to create more presets that suit your needs.   
   You can create multiple presets and switch between them easily by clicking on the corresponding toggle buttons at the top of the controller.

   Image — asset pipeline pending  
   Screenshot showing the My items and To do presets.

To modify your existing presets, click the **Menu** icon that appears when hovering over the **Presets** (▢) icon and select the **Edit presets** option.

Image — asset pipeline pending  
Edit existing presets