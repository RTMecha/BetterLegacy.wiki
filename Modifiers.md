Modifiers are specific code blocks that can be added to an object to perform a specific action.   
Modifiers have two types:
- Actions (Does whatever the name of the modifier suggests)
- Triggers (Checks if the name of the modifier is happening and if it is, allow other modifiers to activate)   

Modifiers exist in Beatmap Objects, Background Objects, Players and Levels (level modifiers based on modern triggers).
## Beatmap Object Modifiers
### Beatmap Object Modifers Actions
- **setPitch**   
   Sets the song pitch multiplied by the audio event keyframe's pitch value.
- **addPitch**   
   Same as above, but additive.
- **setMusicTime**   
   Sets the song time. Recommended for skipping specific parts of a level / song.
- **setMusicTimeStartTime**   
   Sets the song time to where the object spawns. Don't use this by itself, instead include a modifier that will trigger it.
- **setMusicTimeAutokill**   
   Sets the song time to where the object despawns. Good for skipping a section.
- **playSound**   
   Plays a sound located in the level folder or a soundlibrary folder in the beatmaps folder. (soundlibrary is only recommended for offline levels)
- **playSoundOnline**   
   Plays an online sound.   
- **playDefaultSound**   
   Plays a sound located in the game files.
- **audioSource**   
   Works like the playSound modifier, except it aligns the sound time with the music time relative to when the object spawns. Scale X and Y can be used to animate pitch and volume respectively.
- **loadLevel**   
   Loads a level by its folder name and plays it. Only use for sandboxing purposes, as levels shared through the arcade server or a different service could have a different folder name.
- **loadLevelID**   
   Finds a level with a matching arcade ID and plays it. Can be used in both editor and arcade.
- **loadLevelInternal**   
   Loads a level by its folder name within the current level folder and plays it. This modifier is for cases where you have a level located inside another level.
- **loadLevelPrevious**   
   Loads the previously loaded level, if there was any.
- **loadLevelHub**   
   Loads the current hub level, if the player ever entered one during the current play session. (Play session includes from when the player enters the first level to when they return to the arcade)
- **endLevel**   
   Forces the end level screen to occur. For cases where you want to end the level differently from the regular way.
- **quitToMenu**   
   Quits the player to the main menu. Does not save player progress, so be aware of that.
- **quitToArcade**   
   Quits the player to the arcade. Does not save player progress, so be aware of that.
### Beatmap Object Modifers Triggers
- **disableModifier**   
   Prevents all modifiers from running. Useful for debugging.
- **playerCollide**   
   Trigger is active if the object is colliding with the player.
- **playerHealthEquals**   
   Trigger is active if the player's health is equal to the modifier value.

## Background Object Modifiers
### Background Object Modifers Actions
- **setActive**   
   Sets the background active / inactive. If it is inactive, rendering is disabled therefore optimizing a level.
- **animateObject**   
- **copyAxis**   
### Background Object Modifers Triggers
- **timeLesserEquals**   
- **timeGreaterEquals**   
- **timeLesser**   
- **timeGreater**   

## Player Modifiers (yet to be fully implemented)
### Player Modifiers Actions
- **setCustomActive**   
   Sets a custom object active / inactive.
- **kill**   
   Kills the player. Not sure why you would want this but sure, why not.
- **hit**   
   Hits the player. Not sure why you would want this but sure, why not.
- **signalModifier**   
   Based on the Beatmap Object Modifier signalModifier. Only used for cases where a player model is specifically made for a specific level.
### Player Modifiers Triggers
- **actionPress**   
   Checks what button / key of the player is being pressed. (Not implemented, currently only checks for boost buttons)
- **actionDown**   
   Same as above but only when the button / key was pressed.
- **healthEquals**   
- **healthGreaterEquals**   
- **healthLesserEquals**   
- **healthGreater**   
- **healthLesser**   
- **healthPerEquals**   
- **healthPerGreaterEquals**   
- **healthPerLesserEquals**   
- **healthPerGreater**   
- **healthPerLesser**   
- **isDead**   
- **isBoosting**   

Level modifiers require an action and a trigger to be a part of it. (Some triggers will not be ported from alpha, such as the visual novel events or the player bubble.)
## Level Modifiers
### Level Modifers Actions
- **playerlocation**
- **playerboostlock**
### Level Modifiers Triggers
- **none**
- **time**
- **playerhit**
- **playerdeath**
- **levelstart**