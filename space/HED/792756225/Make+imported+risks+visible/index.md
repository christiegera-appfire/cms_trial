# Make imported risks visible

If you’re unable to see your imported risks in the Risk Register, you may have filters, issue limitations, or a JQL query blocking their visibility. To fix this, clear unnecessary filters, make sure the correct issue types are selected, and check the register's JQL query.

## Clear your filters

If you have a different project, issue type, or any other parameters applied in the filters that don’t match your risks, you will be unable to see your risks. To fix this:

1. In the Risk Register, click **Clear filters**.
2. Reapply filters, making sure to only apply filters that match the parameters of your risks.

![Hedge Risk Register with Clear filters button to remove applied filters.](/cms_trial/assets/518d136e-1d99-453d-b852-cf0a940d273e.png)

## Select the correct issue types in Risk Register settings

1. In the Risk Register, click **Settings** > **General settings** > **Issue Types.**
2. Add the issue types you want displayed on the register. Make sure the issue types you want to display are selected.

![Hedge Risk Register settings showing Issue Types field for display configuration.](/cms_trial/assets/7ba365f0-0b93-49cf-9055-65aa55aa745e.png)

## Check the register's JQL query

If the register uses a Jira Query Language (JQL) query, only risks that match the query, the selected projects, and the selected issue types appear in the register.

1. In the Risk Register, click **Settings** > **General settings**.
2. Review the JQL query. Update it so it matches your imported risks, or clear it to show every risk in the selected projects and issue types.
3. Click **Save Changes**.

Learn more about how to [customize your Risk Register](/cms_trial/space/HED/602865672/Customize+the+risk+register/).