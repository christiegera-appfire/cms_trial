# SIL Runner Gadget

Another useful feature of Power Scripts™ for Jira is the ability to randomly run SIL™ scripts on demandusing the SIL Runner Gadget. This enables you to configure a list of scripts that can be run at any time directly from your Dashboard.

Image — asset pipeline pending  
Power Scripts for Jira Cloud gadget settings panel

### Important!

Note that scripts run this way do not have an issue context. Therefore, constructs and keywords like "key" do not have a meaning here (they are undefined). You need to first select the issues to work with, and prefix any standard variables with the issue key.

The following pages provide information about the SIL Runner Gadget: