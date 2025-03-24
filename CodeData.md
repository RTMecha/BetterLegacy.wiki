# Data

### Game
- [GameData](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/GameData.cs)
	- Based on: DataManager.GameData
- [BeatmapObject](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/BeatmapObject.cs)
	- Based on: DataManager.GameData.BeatmapObject
- [EventKeyframe](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/EventKeyframe.cs)
	- Based on: DataManager.GameData.EventKeyframe
- [Prefab](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/Prefab.cs)
	- Based on: DataManager.GameData.Prefab
- [PrefabObject](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/PrefabObject.cs)
	- Based on: DataManager.GameData.PrefabObject
- [BackgroundObject](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/BackgroundObject.cs)
	- Based on: DataManager.GameData.BackgroundObject
- [LevelBeatmapData](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/LevelBeatmapData.cs)
	- Based on: DataManager.GameData.BeatmapData
- [LevelData](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/LevelData.cs)
	- Based on: DataManager.GameData.BeatmapData.LevelData
	- Usage: Stores information to be used for a level, such as default gamemode.
- [BeatmapTheme](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/BeatmapTheme.cs)
	- Based on: DataManager.BeatmapTheme
- [PAAnimation](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/PAAnimation.cs)
	- Usage: custom animation data used for player animations.
- [Modifier](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/Modifier.cs)
	- Based on: ModifierBase
	- Usage: For triggering specific events in a level.
- [ModifierBase](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/ModifierBase.cs)
	- Usage: For triggering specific events in a level.
- [MetaData](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/MetaData.cs)
	- Based on: DataManager.MetaData
- [RectValues](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/RectValues.cs)
	- Usage: For assigning and getting a RectTransforms' values.
- [ProjectArrhythmia](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/ProjectArrhythmia.cs)
	- Usage: Stores default global values related to the Project Arrhythmia application.

### Arcade
- [Level](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Level/Level.cs)
	- Usage: Stores metadata, icon and song and can be used to play a level in-game via [LevelManager](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Managers/LevelManager.cs).
- [LevelCollection](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Level/LevelCollection.cs)
	- Usage: Stores multiple levels, a collection icon and banner.

### Editor
- [TimelineObject](https://github.com/RTMecha/BetterLegacy/blob/master/Editor/Data/TimelineObject.cs)
	- Usage: Stores data for BeatmapObjects, PrefabObjects and EventKeyframes.
- [TimelineMarker](https://github.com/RTMecha/BetterLegacy/blob/master/Editor/Data/TimelineMarker.cs)
	- Usage: Stores data for Markers.
- [PrefabType](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/PrefabType.cs)
	- Based on: DataManager.PrefabType
	- Usage: Organizing Prefabs with names, colors and icons.
- [ObjectEditorData](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/ObjectEditorData.cs)
	- Based on: DataManager.GameData.BeatmapObject.EditorData
	- Usage: Data used for an object in the editor.
- [Marker](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Beatmap/Marker.cs)
	- Based on: DataManager.GameData.BeatmapData.Marker
	- Usage: Organizing sections of a level in the editor.
- [Document](https://github.com/RTMecha/BetterLegacy/blob/master/Editor/Data/Document.cs)
	- Usage: Documentation.
- [LevelPanel](https://github.com/RTMecha/BetterLegacy/blob/master/Editor/Data/LevelPanel.cs)
	- Usage: Storing editor levels.
- [PrefabPanel](https://github.com/RTMecha/BetterLegacy/blob/master/Editor/Data/PrefabPanel.cs)
	- Usage: Storing Prefab panel data.
- [ThemePanel](https://github.com/RTMecha/BetterLegacy/blob/master/Editor/Data/ThemePanel.cs)
	- Usage: Storing Theme panel data.

### Misc
- [Exists](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Exists.cs)
	- Usage: If the object exists.
- [Achievement](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Achievement.cs)
	- Usage: Yet to be implemented custom achievement.
- [LegacyTracker](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/LegacyTracker.cs)
	- Usage: Used for the legacyTail modifier to make objects act like the tail of the Legacy player.
- [Shape](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Shape.cs)
	- Usage: Storing icon, name, type / index and mesh data for PA shapes.
- [Version](https://github.com/RTMecha/BetterLegacy/blob/master/Core/Data/Version.cs)
	- Usage: Struct used for a major.minor.patch (iteration) version.