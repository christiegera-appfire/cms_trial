# Display Message to User

A workflow post function that displays a message on the issue view page to the user triggering the transition.

When you add this post function to a transition and trigger the transition, a message is displayed to the user triggering the transaction as a “flag” in the top right corner of the issue view page. The displayed message (see **Example message**, pictured below) can be customized, including the message type (icon), the message header and body, and action links.

[Unmapped macro: 47fa61b6-fe1c-40c9-b236-623cdbc35833/4d8fa66b-88bf-4899-a37e-5926131c46ac/static/multiexcerpt-fast-include-block-macro — no content to fall back on]

![Display Message post function configuration screen](/cms_trial/assets/a7af0d20-b1c3-4b8b-a9c8-7100bf2ad1fc.png)

JMWE shows an error message on the issue view if any error occurs during the execution of the post function. *This message is displayed only if the current user is a Jira administrator.*

![JMWE error message displayed on a Jira issue for administrators.](/cms_trial/assets/598010ec-f740-4545-aaff-57a4f326eedb.png)

## Options

The two primary options are the message title and the message body. You can set these as static strings or you can use Nunjucks to insert issue or user data into either value; see [Using Nunjucks Templates](/cms_trial/space/JMWEC/465503811/Using+Nunjucks+Templates/) for more information on creating dynamic values.

- **Message title** - Enter the message title (the bold text at the very top of the message flag).
- **Message body** - Enter the message text (the text just below the message title).

## Advanced options

Expand this section to see advanced configurations including which user will run the post function, conditional execution, and delayed execution.

## Message type

You can set the message type, which control the visual appearance of the flag including its icon.

- **Message type** - Select the type of message.
- **Automatically close message** - Automatically close the message without user interaction.

## Action link

You can add an action link to the message which, when clicked, can navigate to another issue or to a selected URL.

- **Add action link** - Add an action link at the bottom of the message flag.

  - **Action title** -Input the title of the action link that will be displayed at the bottom of the message.
  - **Action type** -Select the type of action to be performed.

    - **Navigate to URL** - Input a text that represents a valid URL or a [Nunjucks template](/cms_trial/space/JMWEC/465503811/Using+Nunjucks+Templates/) that returns a valid URL. For example:

      ```groovy
      https://www.appfire.com
      ```
    - **Navigate to another issue:** Input a valid issue key or a [Nunjucks template](/cms_trial/space/JMWEC/465503811/Using+Nunjucks+Templates/) that returns an issue key. For example:

      ```groovy
      TEST-1
      ```

      ```groovy
      {{ issue.fields.parent.key }}
      ```

## Conditional execution

It is possible to configure the post function to execute (or not execute) only in specific circumstances. The **Conditional execution** option sets this behavior:

- **Run this post-function only if a condition is verified**: Select this option to execute this post-function based on the result of a Nunjucks template. See [Conditional execution](https://appfire.atlassian.net/wiki/display/JMWEC/Conditional+execution) for more information.

  - **Condition**: *This option only displays when* ***Run this post-function only if a condition is verified****, above, is checked.* Enter the Nunjucks template as needed.

## Delayed execution

Post functions are provided with an option to delay execution for a set number of seconds using the **Delayed execution** option (Figure 1, right). To delay execution, select the number of seconds to wait until the post function is run; any value between 1 second (the default) up to a maximum of 20 seconds can be selected.

Workflows that depend on post functions being executed in a specific order can fail due to the asynchronous nature of Connect post-functions in **Jira Cloud**. One workaround is to delay the execution of a post function, thereby creating a more predictable execution order. For example, on the approval of a Story you want to create sub-tasks and immediately transition them; in this case, you will have to delay the execution of the Transition Linked Issues post function, so that the sub-tasks are created before they are transitioned.

Where possible, it is recommended to use the [Sequence of post-functions](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=jmwec&title=Sequence%20of%20Post-functions&linkCreation=true&fromPageId=536903766) post function or [Shared action](https://appfire.atlassian.net/wiki/pages/createpage.action?spaceKey=jmwec&title=Shared%20Action%20post-function&linkCreation=true&fromPageId=536903766) post function to execute a series of post functions in a specific sequence instead of applying a delay.