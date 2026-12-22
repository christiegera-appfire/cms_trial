# Financials module onboarding

**About this page**

This page describes features that are supported **only** in [**BigPicture Advanced**](/cms_trial/space/SPM/3451617346/BigPicture+Standard+vs+Advanced/). These features are not available in BigPicture Standard.

## Financials module onboarding (old navigation)

Click to expand the guide

The onboarding process is automatically started when you open the Financials module for the first time in a specific portfolio or project box. The process then leads you through the initial Financials module configuration.

## Portfolio

### Initial configuration

The onboarding workflow leads you through steps that will allow you to start using the Financials module in a specific portfolio.

Once you complete the onboarding for the portfolio, the settings apply to all the initiatives in the portfolio.

If you would rather perform the onboarding for a single initiative, check [the Onboarding for initiative](https://appfire.atlassian.net/wiki/spaces/SPMDRAFT/pages/2258142322/Financials+module+onboarding#Initiative).

### Portfolio initiatives

Make sure that the portfolio has initiatives - projects with tasks (that have dates and effort estimations). You can define them before or use the options available upon choosing the Financials module from the module selector for a portfolio without initiatives:

- Import Jira projects
- Add existing projects

Image — asset pipeline pending  
fianncials-portfolio-onboarding.png

#### Import Jira projects

Start typing to search for Jira projects. Choose a type of BigPicture project to be created based on a Jira project:

- Agile Project
- Classic project
- Hybrid Project
- Program

You can choose to create one BigPicture project or a project for each of the selected items:

Image — asset pipeline pending  
Import Jira Projects dialog with several different Jira projects selected for import.

#### Add existing projects

Choose any required existing projects from a drop-down list:

Image — asset pipeline pending  
Add existing initiatives to this portfolio dialog with example initiatives and projects selected.

### Financials onboarding

Once the portfolio has initiatives, you can start setting up the Financials module. When you first open the Financials module for a box, you will be prompted to create the Financials module configuration. Click the **Let’s Start** button to start the configuration.

Image — asset pipeline pending  
financials-portfolio.png

#### Select period

Choose the timeframe for tracking initiative costs (can be switched later):

- Current quarter
- Current year
- Next quarter
- Next year

#### Configure calculations settings

Task and hourly rate that are the base for the cost calculation:

#### Select initiatives to apply settings to

Choose initiatives within the portfolio that will be considered for financial calculation.

#### How do you estimate work effort?

- Man-days
- Story points

#### Which hourly rate should we use?

- Flat rate - use a single hourly rate for all tasks, regardless of the team.
- Team hourly rate - use the team hourly rate if the tasks are assigned to teams and each team needs a different rate. If the team hourly rate is chosen and a team has not been set, the app sets $100 for the calculations. To define hourly rates for teams, see the [Financials (Administration)](/cms_trial/space/SPM/1918830158/Financials+(Administration)/) page.

#### Flat hourly rate ($)

Set an hourly rate.

The currency symbol is set on the [Financials (Administration)](/cms_trial/space/SPM/1918830158/Financials+(Administration)/) page.

### Finish onboarding

Click **Finish** on the last step of the onboarding. If the charts in the *Planned vs Actual costs* panel are not generated, it means that there are no tasks in the initiatives or the tasks have not been estimated yet.

If the charts are generated, but some of the initiatives are marked with a warning icon, that means those initiatives do not have tasks or the tasks have not been estimated yet. Hover over the warning icon to get more information.

Image — asset pipeline pending  
financials-onboarding-finished.png

## Initiative

### Initial configuration

You can apply financial calculation settings to a single initiative by going to a specific initiative and selecting the Financials module from the module list. The onboarding will take you through a number of steps to complete the initial configuration.

If you’ve already configured financial onboarding for the portfolio, you don’t have to configure it for the initiatives in it. The portfolio rules automatically apply to all initiatives.

### Initiative tasks

Make sure the initiative has tasks (with dates and effort estimations). You can define them before or use the options available upon choosing the Financials module for a specific initiative:

Image — asset pipeline pending  
initiative-onboarding.png

Click **Create new** to add a single task. Click **Define scope** and complete the [Scope definition](/cms_trial/space/SPM/1918634319/Populate+a+box+with+work+items+from+Jira/).

### Financials onboarding

Once the initiative has tasks, you can configure the Financials module.

#### Select period

Choose the timeframe for tracking initiative costs (can be switched later):

- Current quarter
- Current year
- Next quarter
- Next year

#### Calculation settings

Task and hourly rate that will be base for the cost calculation:

#### How do you estimate work effort?

- Man-days
- Story points

#### Which hourly rate should we use?

- Box hourly rate - use a single hourly rate for all tasks, regardless of the team.
- Team hourly rate - use different hourly rates for each team in the initiative.

#### Box hourly rate ($)

Set an hourly rate.

The currency symbol is based on [the Administration setting](/cms_trial/space/SPM/1918830158/Financials+(Administration)/).

### Finish onboarding

Click **Finish** on the last step of the onboarding. You can now see the Financials module with data:

Image — asset pipeline pending  
initiative-onboarding-finished.png

If the charts in the Planned vs Actual costs panel are not generated, there are no tasks in the initiative or the tasks have not been estimated yet.

If the charts are generated, but some of the tasks in the initiative are not present, an error message is displayed:

Image — asset pipeline pending  
financials -onboarding-errors.png

## Financials module onboarding (new navigation)

Click to expand the guide

The onboarding process is automatically started when you open the Financials module for the first time in a specific portfolio or project box. The process then leads you through the initial Financials module configuration.

## Home box

The onboarding workflow guides you through steps to start using the Financials module in the home box level.

Once you complete the onboarding for the Home box, the settings apply to all the boxes

Image — asset pipeline pending  
home-box-onboarding.png

### Period and boxes

Choose a period for which data will be displayed and boxes:

Image — asset pipeline pending  
home-box-onboarding-2.png

### Default calculations

Choose calculation methods that will apply to boxes without cost calculations assigned.

Image — asset pipeline pending  
home-box-3.png

## Portfolio

### Initial configuration

The onboarding workflow guides you through steps to start using the Financials module in a specific portfolio.

Once you complete the onboarding for the portfolio, the settings apply to all the initiatives in the portfolio.

If you would rather perform the onboarding for a single initiative, check the *Initiative* section below.

### Portfolio initiatives

Make sure that the portfolio has initiatives - projects with tasks (that have dates and effort estimations). You can define them before or use the options available upon choosing the Financials module from the module selector for a portfolio without initiatives:

- Import Jira spaces
- Add existing projects

Image — asset pipeline pending  
Screenshot of the splash screen in the Financials module.

#### Import Jira spaces

Start typing to search for Jira spaces. Choose a type of BigPicture project to be created based on a Jira space:

- Agile Project
- Classic project
- Hybrid Project
- Program

You can choose to create one BigPicture project or a project for each of the selected items:

Image — asset pipeline pending  
Screenshot of importing Jira spaces to the Financials module.

#### Add existing projects

Choose any required existing projects from a drop-down list:

Image — asset pipeline pending  
Screenshot of importing existing projects in the Financials module.

### Financials onboarding

Once the portfolio has initiatives, you can start setting up the Financials module. When you first open the Financials module for a box, you will be prompted to create the Financials module configuration. Click the **Let’s Start** button to start the configuration.

Image — asset pipeline pending  
Screenshot of the splash screen in the Financials module.

#### Select period

Choose the timeframe for tracking initiative costs (can be switched later):

- Current quarter
- Current year
- Next quarter
- Next year

#### Configure calculations settings

Task and hourly rate that are the base for the cost calculation:

#### Select initiatives to apply settings to

Choose initiatives within the portfolio that will be considered for financial calculation.

#### How do you estimate work effort?

- Man-days
- Story points

#### Which hourly rate should we use?

- Flat rate - use a single hourly rate for all tasks, regardless of the team.
- Team hourly rate - use the team hourly rate if the tasks are assigned to teams and each team needs a different rate. If the team hourly rate is chosen and a team has not been set, the app sets $100 for the calculations. To define hourly rates for teams, see the [Financials (Administration)](/cms_trial/space/SPM/1918830158/Financials+(Administration)/) page.

#### Flat hourly rate ($)

Set an hourly rate.

The currency symbol is set on the [Financials (Administration)](/cms_trial/space/SPM/1918830158/Financials+(Administration)/) page.

### Finish onboarding

Click **Finish** on the last step of the onboarding. If the charts in the *Planned vs Actual costs* panel are not generated, it means that there are no tasks in the initiatives or the tasks have not been estimated yet.

If the charts are generated, but some of the initiatives are marked with a warning icon, that means those initiatives do not have tasks or the tasks have not been estimated yet. Hover over the warning icon to get more information.

Image — asset pipeline pending  
Screenshot of the dashboard in the Financials module.

## Initiative

### Initial configuration

You can apply financial calculation settings to a single initiative by going to a specific initiative and selecting the Financials module from the module list. The onboarding will take you through a number of steps to complete the initial configuration.

If you’ve already configured financial onboarding for the portfolio, you don’t have to configure it for the initiatives in it. The portfolio rules automatically apply to all initiatives.

### Initiative tasks

Make sure the initiative has tasks (with dates and effort estimations). You can define them before or use the options available upon choosing the Financials module for a specific initiative:

Image — asset pipeline pending  
Screenshot of the onboarding for an initiative in the Financials module.

Click **Define scope** and complete the [add work items from Jira](/cms_trial/space/SPM/1918634319/Populate+a+box+with+work+items+from+Jira/).

### Financials onboarding

Once the initiative has tasks, you can configure the Financials module.

#### Select period

Choose the timeframe for tracking initiative costs (can be switched later):

- Current quarter
- Current year
- Next quarter
- Next year

#### Calculation settings

Task and hourly rate that will be base for the cost calculation:

#### How do you estimate work effort?

- Man-days
- Story points

#### Which hourly rate should we use?

- Box hourly rate - use a single hourly rate for all tasks, regardless of the team.
- Team hourly rate - use different hourly rates for each team in the initiative.

#### Box hourly rate ($)

Set an hourly rate.

The currency symbol is based on [the Administration setting](/cms_trial/space/SPM/1918830158/Financials+(Administration)/).

### Finish onboarding

Click **Finish** on the last step of the onboarding. You can now see the Financials module with data:

Image — asset pipeline pending  
Screenshot of a dashboard in the Financials module after completing the onboarding.

If the charts in the Planned vs Actual costs panel are not generated, there are no tasks in the initiative or the tasks have not been estimated yet.

If the charts are generated, but some of the tasks in the initiative are not present, an error message is displayed:

Image — asset pipeline pending  
Screenshot of the warning message displayed in the Financials module after completing the onboarding.