# Upgrade (migration from BigGantt to BigPicture)

The instructions below are for a switch from BigGantt to BigPicture only (within the same Jira instance).

If you want to generate a BigGantt dump for one Jira instance and import it to BigPicture on a different Jira instance, take a look at the [Staging (migration between instances of the same type)](/cms_trial/space/SPM/1918862176/Staging+(migration+between+instances+of+the+same+type)/) instructions.

## Steps overview

Before you proceed, please read the following instructions carefully and copy all the steps to a clipboard to keep them at hand. Make sure to complete each step:

1. Create a backup of the BigGantt data.
2. Download the BigGantt backup to your machine.
3. Turn off BigGantt.
4. Install BigPicture.
5. Restore the BigGantt backup in BigPicture.

---

### Steps 1 & 2 - create a BigGantt backup and download it

1. Go to BigGantt App Configuration > Advanced > **Database dumps.**

   Image — asset pipeline pending  
   image2021-12-31\_9-51-15.png
2. Press the **New dump**button, add a description and confirm (**Create dump**button).

   Image — asset pipeline pending  
   contentId-3488121777

   Wait for the process to finish:

   Image — asset pipeline pending  
   contentId-3488121777
3. The newly created database dump should appear at the top of the list (page refresh may be needed).
4. **Download**the file and save it on your machine.

   Image — asset pipeline pending  
   contentId-3488121777

### Steps 3 & 4 - turn off BigGantt and install BigPicture

1. Go to Jira Administration > Manage Apps.

   Image — asset pipeline pending  
   contentId-3488121777
2. Disable BigGantt

   Image — asset pipeline pending  
   contentId-3488121777
3. Install the BigPicture plugin.
4. Enter a valid license.
5. Run the BigPicture plugin to start the database configuration process.

   Image — asset pipeline pending  
   contentId-3488121777

   Image — asset pipeline pending  
   contentId-3488121777

### Step 5 - Restore BigGantt database in BigPicture plugin

1. Go to BigPicture Configuration> Advanced > **Database dumps.**
2. Upload the BigGantt dump you created earlier to BigPicture (**Import**button).

   Image — asset pipeline pending  
   contentId-3488121777

   Image — asset pipeline pending  
   contentId-3488121777