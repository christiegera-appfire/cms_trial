# View Salesforce comments in Jira

If Jira Issues are [mapped to Salesforce Cases](/cms_trial/space/CSFJIRA/1854180614/Configure+entity%2C+field%2C+and+value+mappings/), Connector for Salesforce & Jira automatically aggregates comments from [a Salesforce Case associated with a Jira Issue](/cms_trial/space/CSFJIRA/3092284964/Associate+a+Salesforce+record+from+Jira/).

Though pulled from Salesforce, these Salesforce Comments are not stored in Jira.

## View Salesforce comments in a Jira Issue

1. Go to a Jira Issue with which you’ve already associated a Case.
2. Scroll down and click the **Salesforce Comments** tab in the **Activity** section.

Image — asset pipeline pending  
Jira issue Activity section with Salesforce Comments tab selected.

If the associated **Salesforce Case** has any comments, they are shown here.

Image — asset pipeline pending  
Salesforce comment displayed with Private tag in Jira Activity section.

A Salesforce Comment is displayed with a tag to show whether it is **Private** or **Public**. Click the upper section of the *Salesforce Comment* to expand or contract the comment panel.

Image — asset pipeline pending  
Salesforce comment with expandable section to show replies in Jira.

## View Chatter (Case Feed) comments in Jira

### Case Feed (Chatter) comments

Case Feed (Chatter) comments can be posted via the Salesforce Comments tab in a Jira issue.

When someone creates or edits a comment in Jira, a post is made to the Case Feed of the corresponding associated Case object.

You will see Chatter comments in Jira if:

- Your administrator [enabled Chatter Feed setting](/cms_trial/space/CSFJIRA/1873445656/Configure+Chatter/) in Salesforce.
- The Chatter comment satisfies Jira comment privacy and hashtag filters set by your administrator.
- The Chatter post is made in the Case object (another object is not supported).

Image — asset pipeline pending  
Chatter post from Case object displayed in Jira.

### Nested comments

Replies posted to Case Feed (Chatter) comments are automatically nested in Jira but are expanded.

Image — asset pipeline pending  
Nested Chatter comments displayed in Jira via Connector for Salesforce and Jira (Cloud).

Click **View Replies** to expand all available replies from the Case Feed (Chatter) comments:

Image — asset pipeline pending  
view replies from the Case Feed comment

## Related information

- [Filtering Salesforce Comments in Jira Issues](/cms_trial/space/CSFJIRA/1873380322/Filter+Salesforce+comments+in+Jira+work+items/)