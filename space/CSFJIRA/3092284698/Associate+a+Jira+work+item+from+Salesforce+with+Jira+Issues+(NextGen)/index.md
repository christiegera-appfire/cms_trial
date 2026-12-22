# Associate a Jira work item from Salesforce with Jira Issues (NextGen)

Associate a Salesforce record (for example, an Account, a Case, or a Contact) with a Jira work item, from within Salesforce.

By doing so, you can link a Jira work item with the current record, and configure its sync behavior.[unmapped inline: placeholder]

For example, when Salesforce agents receive a Case caused by a known bug, they can associate the Case with an existing Jira work item containing the bug report. This way, both the team working in Jira and the team working in Salesforce can see all related Cases and Jira issues, and push or pull data between the systems.

## Before you start

- Your administrator has completed a [project binding](/cms_trial/space/CSFJIRA/1873379785/Bind+a+space+to+a+connection+(Jira+Cloud)/) as well as [entity and field mappings](/cms_trial/space/CSFJIRA/1854180614/Configure+entity%2C+field%2C+and+value+mappings/) in Jira.
- Your administrator has [configured the Visualforce pages](/cms_trial/space/CSFJIRA/1873511459/Use+Jira+Issues+(NextGen)+with+Visualforce/) required for objects.

## Associate a Salesforce record with a Jira work item

1. In a Salesforce record, click **Associate/Create**.

   Image — asset pipeline pending  
   Associate - Create button in Salesforce record detail view for creating Jira issues.

   The **Associate/Create Jira Issue** window appears.
2. To associate a Jira issue, search for your Jira issue by entering the **Issue Key** or **Issue Summary** in the search box.
3. If there are multiple matches, the most recently created issues appear first.  
   Only issues belonging to Projects bound to the authorized Connection are searchable.

   Image — asset pipeline pending  
   Search results showing recently created Jira issues matching associated Salesforce record.
4. After selecting a Jira issue from the search results, the **Associate Jira Issue**pop-up window will appear.

   Image — asset pipeline pending  
   Associate Jira Issue dialog after selecting an issue from search results.
5. To associate multiple Jira issues,repeat *step 2*and select more Jira issues to associate.
6. You can choose to toggle the following options:

Some combinations are not possible and cannot be selected. Click **Synch Info** for a more detailed explanation of the sync configuration actions.

Image — asset pipeline pending  
Sync configuration actions with Synch Info link showing unavailable association combinations.

**View Only** - Manual and automatic synchronization will be disabled.  
**Auto Pull** - Changes to the associated Jira issue will be pulled automatically to this record.  
**Auto Push** - Changes to this record will be pushed automatically to associated Jira issues given respective triggers are installed.

1. You can also choose what to do after the Jira issue is associated by choosing from the following options:

Image — asset pipeline pending  
Post-association options in Connector for Salesforce and Jira for actions after linking.

• Do nothing  
• Pull from Jira  
• Push to Jira  
• Push to Jira then Pull from Jira  
• Pull from Jira then Push to Jira

1. When you are satisfied with your configuration, click **Associate**.
2. Upon successful association, the **Issue associated successfully** message is shown.  
   **Tiles view:**

   Image — asset pipeline pending  
   Issue associated successfully message in Connector for Salesforce and Jira tiles view.

   **Table view:**

   Image — asset pipeline pending  
   Associated Jira issues displayed in table view format in Connector for Salesforce and Jira.

- Each Jira issue can be associated with a maximum of 1000 Salesforce records.
- You can display up to 50 Jira associations using the Salesforce NextGen Lighting Component.

## Related information

- [Configure an association](/cms_trial/space/CSFJIRA/3091956652/Configure+an+association/)
- [Create a Jira Issue from Salesforce with Jira Issues (NextGen)](/cms_trial/space/CSFJIRA/3092088339/Create+a+Jira+work+item+from+Salesforce+with+Jira+Issues+(NextGen)/)