### Features
- Level Combiner
   - Allows the combining of two or more levels.
- Debugger
   - Only shows if [UnityExplorer](https://github.com/sinai-dev/UnityExplorer) is installed.
- Better Autosaves
   - Right click a level in the editor level list to show the autosaves popup.

### Optimizations
- Lessened the amount of repeating get UI code.

### Fixes
- Selection bug is no more. This was caused by the selection system being handled by a list that is added to rather than a toggle (boolean) value, and it was also caused by applying prefabs not removing the timeline object from the timeline list.

### Misc