### Features
- Level Combiner
   - Allows the combining of two or more levels.
- Debugger
   - Only shows if [UnityExplorer](https://github.com/sinai-dev/UnityExplorer) is installed.
- Better Autosaves
   - Right click a level in the editor level list to show the autosaves popup.
- VG to LS and LS to VG converting.
   - You'll find ways to convert the JSON formats in different places.
- Editor settings
   - Editor info
   - Layer colors editor
   - Marker colors editor

### Optimizations
- Lessened the amount of repeating get UI code.
- Object updating only updates what it needs to.

### Fixes
- Selection bug is no more. This was caused by the selection system being handled by a list that is added to rather than a toggle (boolean) value, and it was also caused by applying prefabs not removing the timeline object from the timeline list.
- Fixed the naming of themes and prefabs being forced to type in a specific way. Prefab names couldn't have spaces but could have numbers and theme names could have spaces but no symbols.
- Empties are no longer selectable in the preview window so they won't get in the way anymore.
- Zooming in object timeline now zooms on the cursor instead of the start of the timeline.

### Misc
- Undo / Redo now applies to object deleting.