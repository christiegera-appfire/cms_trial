# set-message

## Overview

A trigger action that displays a custom screen notification. The message can be customized with a title, message content, and notification style.

Image — asset pipeline pending  
Comala visual editor setmessage trigger action with info message type

This trigger displays the following notification:

Image — asset pipeline pending  
Comala setmessage info notification displayed on a page

When the workflow trigger event occurs, the trigger checks that any required conditions are met, and if they are, the `"set-message"` action displays an on-screen notification message.

## `"set-message"`

The trigger action `"set-message"` creates a message notification and can include a message title and a body.

It can be set as **info**, **warning,** or **error**, and set to auto-close after a specified period or require user acknowledgment.

- **action (*****set-message*****)**

  - **type ❗️** Indicator of the level of the message

    - info
    - warning
    - error
  - **title**  **❗️** For adding a title to the message
  - **body❗️** For adding the content for the body of the message

---

### ❗️ Mandatory parameters

**type**

The `"type"` parameter value must be included.

**title**

You must add a title for the message

**body**

The `"body"` parameter value must be included.

---

### Trigger example

```text
"triggers":
[
	{"event": "on-change-state",
	"conditions":
	[
		{"state":"Expired"}
	],
	"actions":
	[
		{"action": "set-message",
			"type": "info",
			"title": "Stale content",
			"body": "Content may be out of date"}
	]}
]
```

The above `trigger` listens for a state change event to the **Expired** state and displays an on-screen message notification on the change of state.

Image — asset pipeline pending  
Comala setmessage info notification displayed on a page

The message **Type** can be changed in the visual editor.

Image — asset pipeline pending  
Comala setmessage trigger message type dropdown options

- **Warning** message

Image — asset pipeline pending  
Comala setmessage warning notification displayed on a page

- **Error** message

Image — asset pipeline pending  
Comala setmessage error notification displayed on a page

All messages can be removed using the `"clean-messages"` trigger action.

Custom email notifications can be sent using the `"send-email"` trigger action.