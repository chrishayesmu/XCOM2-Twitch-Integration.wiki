**Actions** are the basic building block of Twitch events. An action causes something to occur: usually in the game world, but possibly not. In-game actions could be healing a unit, summoning reinforcements, or granting a temporary stat buff. Out-of-game actions would include starting a Twitch poll or timing out a user from chat. These are only examples; much more is possible, especially for modders willing to write some code.

## Action classes

The following action classes are available from the Twitch Integration mod:

| Class | Target | Works in Tactical | Works in Strategy | Description | 
| ----- | ------ | ----------------- | ----------------- | ----------- |
| ActivateAbility  | Units | Yes | No | Immediately activates an ability on a unit, targeting that unit. If the ability doesn't exist on the unit, it will be granted for the duration of the battle. |
| CombineActions  | Special | Yes | Yes | |
| ConsoleCommand | N/A | | | |
| ModifyActionPoints | Units |  | | |
| ModifyAmmo | Units |  | | |
| RollTheDice | Units |  | | |
| SpawnUnits | N/A |  | | |
| TimeoutUser | Units |  | | |