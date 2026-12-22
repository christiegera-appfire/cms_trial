# Use Jira custom fields with historical values

**About this page**

This page describes features that are supported **only** in [**BigPicture Advanced**](/cms_trial/space/SPM/3451617346/BigPicture+Standard+vs+Advanced/). These features are not available in BigPicture Standard.

## Use Jira custom fields with historical values (old navigation)

Click to expand the guide

If you decide to use Jira custom fields in prioritization formulas as a replacement for existing prioritization metrics, you may want to preserve the historical values in those custom fields. This can be achieved by exporting data from the Priorities module and importing it into Jira using Jira’s import functionality.

1. Create custom fields in Jira that mirror the priority metrics (e.g., an Ease custom field).

   Image — asset pipeline pending  
   image-20260108-095051.png
2. Add these custom fields to the appropriate Jira screens for the relevant spaces so they are visible on all work item types.
3. In **BigPicture** > **Priorities module**, click the **Export table in CSV** button.

   Image — asset pipeline pending  
   image-20260109-080205.png
4. In the exported file, split the work item key and summary into separate columns and save the file as a CSV.

   Image — asset pipeline pending  
   image-20260109-080242.png
5. In Jira admin settings, go to **System** > **Import and Export**, then click **External System Import**.
6. **Important:** Switch to the old experience (the new experience does not allow updating existing tickets).

   Image — asset pipeline pending  
   image-20260108-100508.png
7. Follow the steps in the wizard and select the appropriate Jira space.
8. Map CSV fields to Jira fields. Make sure to map the work item key. If a work item with the same key already exists in Jira, it will be updated.

   Image — asset pipeline pending  
   image-20260108-100808.png
9. Run the import.
10. In **BigPicture** > **Priorities module**, add the newly created custom fields to the template. Do not change the formula or remove any metrics at this stage.   
    IMPORTANT Do NOT delete metrics until you verify that the custom fields have the same values as the Priorities module’s metrics.
11. Only after confirming that all custom fields contain the correct values can you modify the formula.

    Image — asset pipeline pending  
    image-20260108-101350.png

## Use Jira custom fields with historical values (new navigation)

Click to expand the guide

If you decide to use Jira custom fields in prioritization formulas as a replacement for existing prioritization metrics, you may want to preserve the historical values in those custom fields. This can be achieved by exporting data from the Priorities module and importing it into Jira using Jira’s import functionality.

1. Create custom fields in Jira that mirror the priority metrics (e.g., an Ease custom field).

   Image — asset pipeline pending  
   image-20260108-095051.png
2. Add these custom fields to the appropriate Jira screens for the relevant spaces so they are visible on all work item types.
3. In **BigPicture** > **Priorities module**, click the **Export table in CSV** button.

   Image — asset pipeline pending  
   Screenshot of the Export button in the Priorities module.
4. In the exported file, split the work item key and summary into separate columns and save the file as a CSV.

   Image — asset pipeline pending  
   image-20260109-080242.png
5. In Jira admin settings, go to **System** > **Import and Export**, then click **External System Import**.
6. **Important:** Switch to the old experience (the new experience does not allow updating existing tickets).

   Image — asset pipeline pending  
   image-20260108-100508.png
7. Follow the steps in the wizard and select the appropriate Jira space.
8. Map CSV fields to Jira fields. Make sure to map the work item key. If a work item with the same key already exists in Jira, it will be updated.

   Image — asset pipeline pending  
   image-20260108-100808.png
9. Run the import.
10. In **BigPicture** > **Priorities module**, add the newly created custom fields to the template. Do not change the formula or remove any metrics at this stage.   
    IMPORTANT Do NOT delete metrics until you verify that the custom fields have the same values as the Priorities module’s metrics.
11. Only after confirming that all custom fields contain the correct values can you modify the formula.

    Image — asset pipeline pending  
    Screenshot of historical values in the Priorities module.