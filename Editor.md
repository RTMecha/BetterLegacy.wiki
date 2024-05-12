### Features
- Level Combiner
   - Allows the combining of two or more levels.
- Debugger
   - Only shows if [UnityExplorer](https://github.com/sinai-dev/UnityExplorer) is installed.
- Better Autosaves
   - Right click a level in the editor level list to show the autosaves popup.
- VG to LS and LS to VG converting.
   - You'll find ways to convert the JSON formats in different places.

### Optimizations
- Lessened the amount of repeating get UI code.
- Object updating only updates what it needs to.

### Fixes
- Selection bug is no more. This was caused by the selection system being handled by a list that is added to rather than a toggle (boolean) value, and it was also caused by applying prefabs not removing the timeline object from the timeline list.

### Misc