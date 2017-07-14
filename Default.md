# Functionalities  
Functionalities in the Default category are:  
  
* **Combat Entered/Left State**  
This functionality can be used to specify when the system enters/leaves a Combat State for changing music, camera or triggering reward system.  
To use this functionality, make use of `CombatEnteredEvent` and `CombatLeftEvent`. Trigger these events when you need the player to enter/leave combat state. The event handlers for these events will specify the changes that need to occur, that differ the normal state from the combat state.  
For eg. The event handler for `CombatEnteredEvent` will stop the music of normal state, start combat state specific music and change camera angle. The event handler for `CombatLeftEvent` will end the music, start the music that was in normal state and revert the camera angle as it was in the normal state.  
  
# Misc  
  A very basic faction system is introduced in this category that makes use of **CombatEntered/Left State** functionality. Modders are free to create their own faction system and use the **CombatEntered/Left State** functionality with their own faction system.