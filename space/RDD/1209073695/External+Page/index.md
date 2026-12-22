# External Page

## Overview

This gadget lets you insert a URL to embed a webpage to integrate external web content directly into dashboards, providing quick access to external websites without leaving the dashboard. It uses an iframe for this purpose.

Image — asset pipeline pending  
A Jira dashboard editing screen with a custom charts table on the left and an Appfire external page on the right.

You can only use approved domains that your admin adds on the [Allowed external domains](/cms_trial/space/RDD/4041932988/Manage+allowed+external+domains/) page in Global Settings.

## Configuration

1. Enter a **Name** for the gadget.
2. Enter the URL for the external page you’d like to include on your dashboard and click **Save**.

Image — asset pipeline pending  
External Page gadget configuration page

This gadget automatically blocks URLs that restrict embedding due to security settings, for example, X-Frame-Options or Content-Security-Policy headers.