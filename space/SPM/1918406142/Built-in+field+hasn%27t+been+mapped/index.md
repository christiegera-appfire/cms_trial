# Built-in field hasn't been mapped

The general field mapping on the host platform (for example, the Jira instance on which you have installed BigPicture) hasn't been done for a particular field.

The mapping of tasks in a particular Box is irrelevant. The check is performed just for the general mapping of the primary instance.

**Example**

BigPicture is installed on the "nostromo2" Jira instance. The host platform mapping is:

Image — asset pipeline pending  
image2021-6-14\_13-17-17.png

The general mapping is on the left:

Image — asset pipeline pending  
image2021-6-14\_13-18-17.png

To avoid the error when sorting by "End date" or "Start date," the following fields have to be mapped:

Image — asset pipeline pending  
image2021-6-14\_13-19-29.png

## Built-in fields

The mapping must be done if you want to sort tasks using the built-in field.