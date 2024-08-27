# Data

### Game
- [GameData](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/GameData.cs)
	Based on: DataManager.GameData
- [BeatmapObject](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/BeatmapObject.cs)
	Based on: DataManager.GameData.BeatmapObject
- [EventKeyframe](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/EventKeyframe.cs)
	Based on: DataManager.GameData.EventKeyframe
- [Prefab](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Prefab.cs)
	Based on: DataManager.GameData.Prefab
- [PrefabObject]
	Based on: DataManager.GameData.PrefabObject
- [BackgroundObject](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/BackgroundObject.cs)
	Based on: DataManager.GameData.BackgroundObject
- [LevelBeatmapData](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/LevelBeatmapData.cs)
	Based on: DataManager.GameData.BeatmapData
- [LevelData](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/LevelData.cs)
	Based on: DataManager.GameData.BeatmapData.LevelData
	Usage: Stores information to be used for a level, such as default gamemode.
- [BeatmapTheme](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/BeatmapTheme.cs)
	Based on: DataManager.BeatmapTheme
- [PAAnimation](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/PAAnimation.cs)
	Usage: custom animation data used for player animations.
- [Modifier](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Modifier.cs)
	Based on: ModifierBase
	Usage: For triggering specific events in a level.
- [ModifierBase](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/ModifierBase.cs)
	Usage: For triggering specific events in a level.
- [MetaData](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/MetaData.cs)
	Based on: DataManager.MetaData
- [RectValues](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/RectValues.cs)
	Usage: For assigning and getting a RectTransforms' values.
- [ProjectArrhythmia](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/ProjectArrhythmia.cs)
	Usage: Stores default global values related to the Project Arrhythmia application.

### Arcade
- [Level](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Level.cs)
	Usage: Stores metadata, icon and song and can be used to play a level in-game via [LevelManager](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Managers/LevelManager.cs).
- [LevelCollection](https://github.com/RTMecha/BetterLegacy/blob/master/Core/LevelCollection.cs)
	Usage: Stores multiple levels, a collection icon and banner.

### Editor
- TimelineObject
	Usage: Stores data for BeatmapObjects, PrefabObjects and EventKeyframes.
- TimelineMarker
	Usage: Stores data for Markers.
- PrefabType
	Based on: DataManager.PrefabType
	Usage: Organizing Prefabs with names, colors and icons.
- [ObjectEditorData](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/ObjectEditorData.cs)
	Based on: DataManager.GameData.BeatmapObject.EditorData
	Usage: Data used for an object in the editor.
- Marker
	Based on: DataManager.GameData.BeatmapData.Marker
	Usage: Organizing levels in editor.

### Misc
- [Exists](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Exists.cs)
	Usage: If the object exists.
- [Achievement](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Achievement.cs)
	Usage: Yet to be implemented custom achievement.
- [LegacyTracker](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/LegacyTracker.cs)
	Usage: Used for the legacyTail modifier to make objects act like the tail of the Legacy player.