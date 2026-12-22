# Database dumps

A backup of the app creates a dump of only the application database.It does not include Jira issue data (Jira backup is a separate process that creates a Jira backup file).

**Limitations**:

- Data from the [Priorities module](/cms_trial/space/SPM/1918504313/Priorities/) is not included in a backup. It cannot be restored using a database dump.
- Data from the [OKR module](/cms_trial/space/SPM/1918405440/Objectives+%26+Key+Results+(OKR+module)/) is not included in the backup. It cannot be restored using a database dump. The OKR [import](/cms_trial/space/SPM/1918406659/Import+OKRs/)/[export](/cms_trial/space/SPM/1918668919/Export+OKRs/) functionality can be used for OKRs.

Image — asset pipeline pending  
contentId-1918798975

## Jira backup vs App restore

Jira and BigPicture store their data separately.

Creating a dump of the app data is not a Jira backup.

BigPicture **App Configuration** > **Advanced** > **Database dumps** lets you create (and download) a backup of the state of the BigPicture app.

Image — asset pipeline pending  
image2022-1-3\_13-17-32.png

## How does an app restore work?

An app restore overwrites current app data and replaces it with the state saved in the dump. There is no possibility of merging two different states of the app:

- You can't combine two dumps
- You can't amend an existing state

Image — asset pipeline pending  
contentId-1918798975