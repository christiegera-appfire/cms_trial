# Chatter posts on the Jira Comment component are visible to admins only

Users without the **View All Data** permission enabled in their Salesforce profile cannot view Chatter comments and posts in the Jira Comment component.

View for admins:

Image — asset pipeline pending  
Chatter posts in Jira Comment component view visible to administrators.

When a user with limited permissions attempts to view Chatter content in Jira, they see a restricted view compared to administrators:

Image — asset pipeline pending  
Restricted Jira Comment view for users with limited permissions compared to admins.

This limitation occurs because the Jira Comment component uses the Salesforce `FeedItem`query to load Chatter posts, which requires the **View All Data** permission. To learn more, see [Salesforce API Objects: FeedItem](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_feeditem.htm).

## Solution

To allow users to load the Chatter comments and posts in the Jira Comment component, the administrator needs to follow the steps:

1. In Salesforce, go to **Setup** > **Users** > **Profiles**.
2. Select the profile of the users who need access to Chatter comments in Jira and click **Edit**.
3. Locate and enable the **View All Data** permission.

Image — asset pipeline pending  
Salesforce permission settings with View All Data option enabled in Connector for Salesforce and Jira (Cloud).

1. Click **Save**.