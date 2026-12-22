# Get started with Planning Poker

## Run your first estimation game in Planning Poker

**Estimated time**: about 5 minutes

**No admin access needed.** Once Planning Poker is installed on your organization, any user can create or join a game.

> In this guide, you'll create your first Planning Poker estimation game, invite participants, estimate work items, and complete your first estimation session.
>
> Planning Poker turns work item estimation into a live, consensus-based team activity, right inside Azure DevOps, no separate tool or spreadsheet.

Image — asset pipeline pending  
Planning Poker for Azure DevOps team estimation session with live consensus-based voting interface.

## Before you begin

Before you start, confirm that:

- You have access to an Azure DevOps project.
- Planning Poker is installed for your Azure DevOps organization. See [Install Planning Poker in Azure DevOps](/cms_trial/space/POKERADO/3341353014/Install+Planning+Poker+in+Azure+DevOps/).
- Your project already contains the work items you want to estimate.
- Anyone participating in the estimation session has access to the same project.

## Create your first estimation game

1. 1

   Open Planning Poker. In your Azure DevOps project's left-hand menu, open **Boards** and select **Planning Poker**.
2. 2

   Click [**+ Create Game**](https://support.appfire.com/space/POKERADO/3315008376/Create+game) and give it a name.
3. 3

   Select one or more [work items to estimate](https://support.appfire.com/space/POKERADO/3315008376/Create+game#Work-item-selection).
4. 4

   Click **Share game** to invite your team to vote.

   Image — asset pipeline pending  
   Planning poker game screen
5. 5

   Pick a card from your deck ([Fibonacci, T-shirt sizes, or whatever your team has configured](/cms_trial/space/POKERADO/3562700831/Configure+game+settings+and+card+decks/)) to vote for the first item.

   Image — asset pipeline pending  
   Card selection screen in Planning Poker for Azure DevOps showing voting deck options.

   **Playing solo right now?** Open the game's participant link in a second browser window (or hand it to a teammate). The reveal step is more meaningful with a second vote to compare against.
6. 6

   Click **Reveal** to see everyone's card side by side. If votes match, click **Accept** to save the estimate straight to the work item. If they don't match, discuss and vote again until you agree!

   Image — asset pipeline pending  
   Reveal button in Planning Poker for Azure DevOps

   Repeat for each remaining item in the game. Once everything's estimated, the moderator can end the game.

   #### Re-voting and re-estimating

   If votes don’t line up, the moderator can reset the round so that the team votes again, as many rounds as it takes to reach agreement. The same flow works for re-estimating work: reopen a game (or start a new one) on items that rolled over from a previous sprint and re-vote so the estimate reflects what the team now knows.

---

**Distributed team?** Async games let people vote on their own schedule instead of needing everyone live at once. See [Use async estimation for distributed teams](/cms_trial/space/POKERADO/3560898577/Use+async+estimation+for+distributed+teams/) to learn how this may be the best feature in Planning Poker!

**Pro-tip!**

Skip the full game next time. Estimate directly from a work item's detail view using the embedded Planning Poker section.

Image — asset pipeline pending  
Embedded Planning Poker module on work item