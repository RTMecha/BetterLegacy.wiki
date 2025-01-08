BetterLegacy features a completely overhauled interface / menu system. The new system is capable of a lot more compared to the original system, such as JSON and built-in code support.

Layout Types:
- Grid
- Vertical
- Horizontal

Element Types:
- Auto
	- Can automatically generate a specific set of elements
	- Includes "TopBar" and "BottomBar".
- Prefab
	- An instance of an element prefab.
- For
	- Generates a list of elements from a provided prefab.
- Event
	- Doesn't generate any UI, only runs functions when spawned.
- Image
	- Spawns an image.
- Text
	- Spawns a text that is interpolated through it's anim length.
- Button
	- Spawns a button that acts like the text element, except is interactable with keyboard, controller and mouse once the interface is done interpolating.