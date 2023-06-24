Since this is a video game, you don't just open the game and immediately start playing. And when you die you do not just go back to the start right away. Each game state will be defined here.

## Main Menu
While in the main menu, most of the normal controls are enabled as would expect. You can change settings via a settings menu on the wall of some sort. Somewhere there should be a doorway leading to the start of the game. It should be essentially impossible to die in this room. No enemies spawn and most of the harm mechanics are disabled.

## Start Game State
Only accessible through the main menu, this room should be small and contains some starter equipment. Somewhere is a door to enter the first stage of the game. Should once again not be able to feasibly die while in this room. Using the [[portal|Portals]] system, you will not be able to go back the way you came in.

## Stage State
The game has either just started or you have been playing for a while now. This state is accessed from the start game state and the stage transition state. Every stage will have one continuation point into another stage transition and an extraction point. Equipment can be collected during the stage among other things. Enemies are around and dying is possible. Injury states are enabled.

## Stage Transition
Acts as a small break between stages. You are mostly safe here albeit you can still be hurt if you aren't careful. Enemies will never naturally go into these areas but will gladly follow you if you aren't careful. 

## Fail State
You died! Could be by your hand or by an enemy. Either way, you lose all your stuff since it's a rogue-lite after all. Any [[XP|XP]] gained during the run will also be halved here as well. After dying you are brought back to the menu screen but not before being reaped to a failure zone which will lead back to the menu state.

## Exit State
After surviving the stage state. You can exit into this state. You can NOT go back into the stage once you are in this state. [[Bleeding|Bleeding]] will not stop here but some medical supplies can be found if you make it back to the menu screen. Generally, this state is safe, just a cave with a portal leading back to the menu area.