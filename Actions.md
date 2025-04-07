**Actions** are the basic building block of Twitch events. An action causes something to occur: usually in the game world, but possibly not. In-game actions could be healing a unit, summoning reinforcements, or granting a temporary stat buff. Out-of-game actions would include starting a Twitch poll or timing out a user from chat. These are only examples; much more is possible, especially for modders willing to write some code.

Actions are not used by themselves, but rather are plugged in as the result of a [chat command](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Chat-Commands), [channel point reward](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Channel-Point-Rewards), or [poll result](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Polls). 

## Action classes

The following action classes are available from the Twitch Integration mod. For details on each action type and how to set them up, visit their individual pages.

| Class | Target | Works in Tactical | Works in Strategy | Description | 
| ----- | ------ | ----------------- | ----------------- | ----------- |
| [ActivateAbility](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_ActivateAbility) | Units | Yes | No | Immediately activates an ability on a unit, targeting that unit. If the ability doesn't exist on the unit, it will be granted for the duration of the battle. |
| [CombineActions](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_CombineActions) | Special | Yes | Yes | |
| [ConsoleCommand](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_ConsoleCommand) | N/A | Yes | Yes | Executes a specified console command. Some placeholders in the command string can be automatically replaced. |
| [ModifyActionPoints](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_ModifyActionPoints) | Units | Yes | No | Adjusts how many |
| [ModifyAmmo](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_ModifyAmmo) | Units | Yes | No | |
| [RollTheDice](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_RollTheDice) | Units | Yes | No | |
| [SpawnUnits](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_SpawnUnits) | N/A | Yes | No | |
| [TimeoutUser](https://github.com/chrishayesmu/XCOM2-Twitch-Integration/wiki/Actions:-X2TwitchEventActionTemplate_TimeoutUser) | Units | Yes | Yes | |