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