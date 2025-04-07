# Overview

[X2TwitchEventActionTemplate_TargetsUnits](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/blob/master/Twitch%20Integration/Src/TwitchIntegration/Classes/X2TwitchEventActionTemplate_TargetsUnits.uc#L4) is the base class for most Twitch Integration [actions](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions). It provides functionality for randomly selecting targets according to some criteria, and also allows for validating targets in contexts where they aren't randomly selected.

# How unit targeting works

Unit targeting depends on the context in which an action is used. In general,

1. If an action can be tied directly to a viewer, and
2. That viewer owns a unit in-game, and
3. That unit exists in the current game context

then the action will **not** use random targeting; it will target the viewer's unit.

## 1. Tying an action to a viewer

This means that the viewer is directly and solely responsible for the action being invoked. Currently, that means they've used a [chat command](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Chat-Commands) or [channel point reward](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Channel-Point-Rewards). Other action triggers, such as [polls](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Polls), aren't directly tied to any single viewer, and will therefore always use random targeting.

## 2. Viewer owns a unit in-game

This rule is straightforward; whether the viewer owns a unit. This could be a random raffle in the current mission, or a soldier granted to the unit, etc.

## 3. Viewer's unit exists in the current game context

The unit needs to exist where the game is. If you're in the middle of a mission, and the viewer owns a unit that's sitting back in the Avenger's barracks, then the action won't be able to target it.

(Note that modded actions added by others may choose not to enforce this rule. For example, someone could add an action that calls in a viewer's unit from the barracks as reinforcements. This rule holds for actions added by Twitch Integration itself, though.)

# How random targeting works

When random targeting is in use, there are many factors to determine who the targets should be. The action will first filter out units that aren't eligible to be targeted, then prioritize the remaining targets per configuration. For example, an action may target only enemies that are not immune to stun, then prioritize the matching unit with the highest HP.

The following configuration values are available for filtering targets:

| Field | Type | Default | Description | 
| ----- | ---- | ------- | ----------- |
| UnitTeams | Array of ETeam | Empty | |
| IncludeCivilians | Boolean | False | |
| IncludeConcealed | Boolean | False | |
| IncludeDead      | Boolean | False | |
| IncludeLiving    | Boolean | False | |
| RequireNotImmuneToDamageTypes | Array of names | Empty | |
