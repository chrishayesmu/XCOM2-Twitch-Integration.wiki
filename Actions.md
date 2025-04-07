# Overview

**Actions** are the basic building block of Twitch events. An action causes something to occur: usually in the game world, but possibly not. In-game actions could be healing a unit, summoning reinforcements, or granting a temporary stat buff. Out-of-game actions would include starting a Twitch poll or timing out a user from chat. These are only examples; much more is possible, especially for modders willing to write some code.

Actions are not used by themselves, but rather are plugged in as the result of a [chat command](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Chat-Commands), [channel point reward](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Channel-Point-Rewards), or [poll result](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Polls). They can also be used for the outcomes of other actions, such as when [rolling the dice](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_RollTheDice).

# Action targets

The majority of actions target one or more units. This could either be a unit owned by the person causing an action to occur (e.g. the viewer using a chat command), or the targets can be randomly selected according to some criteria. It is important to read and understand [how action targeting works](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_TargetsUnits).

## Naming conventions

Among the actions added by Twitch Integration, there is a convention for naming actions based on what they target. This helps keep them straight while digging through the many config files in use. I would strongly advise anyone adding custom actions to follow the same convention.

Actions are named `TwitchAction_{ActionEffect}_{NumTargets}{TargetTeam}`.

* `ActionEffect` is a quick description of what the action does, e.g. `GrowUnitModel` or `FullyHeal`. 
* `NumTargets` describes how many units the action targets, which is either `One` or `All` for actions included with Twitch Integration. 
* `TargetTeam` describes which teams are eligible targets; Twitch Integration uses `Ally` or `Allies` to mean XCOM + Resistance units, `Enemy` or `Enemies` to mean any of the enemy teams (alien, Lost, or TeamOne/TeamTwo for modded enemies), and `Target` or `Targets` for actions which are team-agnostic. If adding actions that can target any team plus civilians, use `Unit` or `Units` instead.

Following this, we can easily tell that `TwitchAction_GrowUnitModel_AllEnemies` will make every enemy large; that `TwitchAction_BecomeInvincible_OneAlly` will make a friendly unit unkillable; and that `TwitchAction_MediumDetonation_OneTarget` is going to explode somebody, somewhere.

# Action validity

Before any action is used, Twitch Integration will first check whether it is valid. Validity depends on the action, its target, and the current game state. For example, if an action's effect is to fully heal a unit, it might be considered invalid if the target is not injured. Similarly, an action to remove ammo from a gun would be invalid if the gun is already empty.

The upshot of this is that actions won't be considered if they aren't valid. For example, when [rolling the dice](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_RollTheDice), only valid actions are in the outcome list. However, this also means that chat commands may appear to do nothing if their associated actions aren't valid when the command is used. Keep this in mind when setting up custom Twitch events.

# Action classes

The following action classes are available from the Twitch Integration mod. For details on each action type and how to set them up, visit their individual pages.

| Class | Target | Works in Tactical | Works in Strategy | Description | 
| ----- | ------ | ----------------- | ----------------- | ----------- |
| [ActivateAbility](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_ActivateAbility) | Units | Yes | No | Immediately activates an ability on a unit, targeting that unit. If the ability doesn't exist on the unit, it will be granted for the duration of the battle. |
| [CombineActions](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_CombineActions) | Special | Yes | Yes | |
| [ConsoleCommand](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_ConsoleCommand) | N/A | Yes | Yes | Executes a specified console command. Some placeholders in the command string can be automatically replaced. |
| [ModifyActionPoints](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_ModifyActionPoints) | Units | Yes | No | Adjusts how many action points the unit has. |
| [ModifyAmmo](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_ModifyAmmo) | Units | Yes | No | Adjusts how much ammo is in the unit's primary weapon. |
| [RollTheDice](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_RollTheDice) | Units | Yes | No | Rolls from a weighted list of other actions, choosing one to apply to the target unit. |
| [SpawnUnits](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_SpawnUnits) | N/A | Yes | No | Spawns an encounter into the mission. This could be friendly or enemy, depending on the encounter's setup. |
| [TimeoutUser](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_TimeoutUser) | Units | Yes | Yes | Times out a user in Twitch chat for a fixed duration. |