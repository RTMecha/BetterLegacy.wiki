The editor is one of the primary focuses of BetterLegacy, with a ton of new features, fixes and general QOL improvements.

## Features
### Level Combiner
Allows the combining of two or more levels.   
![editor_level_combiner](https://github.com/user-attachments/assets/fab6ba03-6cd2-4154-9922-596cd9ecfa4e)

### Debugger
Only shows if [UnityExplorer](https://github.com/sinai-dev/UnityExplorer) is installed.

### Context Menu
Right click things in the editor UI to show a context menu. This adds a ton of functions for you to use when using the editor.

### VG to LS and LS to VG converting.
You'll find ways to convert the JSON formats in different places.   
If you want to convert from VG to LS, you'll find a button for that under the File dropdown.
[1.7.0+] You can also load a level made in the VG format in the editor, but themes will not load.

### Editor settings
Editor info   
Layer colors editor   
Marker colors editor

## Optimizations
Lessened the amount of repeating get UI code.   
Object updating only updates what it needs to.

## Fixes
Selection bug is no more. This was caused by the selection system being handled by a list that is added to rather than a toggle (boolean) value, and it was also caused by applying prefabs not removing the timeline object from the timeline list.   
Fixed the naming of themes and prefabs being forced to type in a specific way. Prefab names couldn't have spaces but could have numbers and theme names could have spaces but no symbols.   
Empties are no longer selectable in the preview window so they won't get in the way anymore.   
Zooming in object timeline now zooms on the cursor instead of the start of the timeline.

## Misc
Undo / Redo now applies to object deleting.   
Clicking the mouse scrollwheel on an input field will usually flip the value to either positive or negative. (however doing this on the Editor Layer input field will only show a notification detailing a list of layers that have objects)   
Scrolling on an input field will increase / decrease the value by a specific amount. This was added to all event keyframe editors since they didn't have it for some reason.