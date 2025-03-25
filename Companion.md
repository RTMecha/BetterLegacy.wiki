Say hello to Example! He's the blue rabbit (yes, he's a rabbit, not a dog) you see when you open the game.

As of 1.7.0 (snapshot-2025.1.3), he doesn't do much other than keep you company. Below is a list of things that are planned:

- Customization
- Tutorials
- Editor Helper
- More Interactions

### For 1.7.0 release:
Example is built out of several modules that handle different aspects of him.
- ExampleBrain
	Controls his behavior.
- ExampleChatBubble
	His dialogue bubble.
- ExampleCommands
	A chat / command popup that allows the user to talk with Example.
- ExampleInteractions
	How Example can be interacted with.
- ExampleModel
	Example's model.
- ExampleOptions
	Options menu that shows up when you right click him.

Each module can (hopefully) be customized via an addon.

Let's say we want to register some new dialogue.
First, let's override ExampleChatBubble with our own:
```csharp
using BetterLegacy.Companion.Data;
using BetterLegacy.Companion.Data.Parameters;
using BetterLegacy.Companion.Entity;

public class CustomChatBubble : ExampleChatBubble
{
	public override void RegisterDialogues()
	{
		// Ensures that the original dialogue is registered. If you don't want the original dialogue, then skip this.
		base.RegisterDialogues();

		// Registered dialogues are a group of dialogues that Example can say.
		dialogues.Add(new ExampleDialogueGroup(CustomDialogues.CUSTOM_DIALOGUE, new ExampleDialogue[]
		{
			// Regular dialogue with no checks.
			new ExampleDialogue((companion, parameters) => "Hi!! This is custom dialogue!"),

			// Dialogue with a default check.
			new ExampleDialogue((companion, parameters) => "Check is true!",
				parameters => reference.interactions.Check(ExampleInteractions.Checks.IS_HAPPY)),
		}));

		// Overrides an existing dialogue.
		OverrideDialogue(Dialogues.PLAYER_DEATH, new ExampleDialogueGroup(Dialogues.PLAYER_DEATH, new ExampleDialogue[]
		{
			new ExampleDialogue((companion, parameters) => 
			{
				// parameters should be PlayerDialogueParameters, which contains a reference to what player is causing this dialogue to be said.
				if (parameters is PlayerDialogueParameters playerParameters && playerParameters.player)
					reutrn $"Player {playerParameters.player.index + 1} died!";
				
				// return null dialogue in case nothing was said.
				return NULL_DIALOGUE;
			}, parameters => parameters is PlayerDialogueParameters), // prevent anything from being said if the parameters aren't correct.
		}));
	}

	/// <summary>
	/// Library of custom dialogues. This is for easily referencing registered dialogues from other places.
	/// </summary>
	public static class CustomDialogues
	{
		/// <summary>
		/// Summary of the context of the dialogue.
		/// </summary>
		public const string CUSTOM_DIALOGUE = "Custom Dialogue";
	}
}
```

Then, in our addon let's set a custom initialization:
```csharp
using BetterLegacy.Companion.Entity;

// plugin code
// ..

void Awake()
{
	// Overrides the default module with our own. getDefault is called whenever Example is initialized.
	ExampleChatBubble.getDefault = () =>
	{
		var customChatBubble = new CustomChatBubble();
		customChatBubble.InitDefault();
		return customChatBubble;
	};
}

```

Module attributes demonstration:
```csharp

 // adds the attribute to the module.
Example.Current.chatBubble.AddAttribute("SOME_KIND_OF_ATTRIBUTE", 0.0, 0.0, 1.0);

// gets the attribute we added
var attribute = Example.Current.chatBubble.GetAttribute("SOME_KIND_OF_ATTRIBUTE");

CoreHelper.Log($"Attribute: {attribute.Value}"); // outputs 0.0

attribute.Value = 1.0;

CoreHelper.Log($"Attribute: {attribute.Value}"); // outputs 0.0

attribute.Value = 1000.0;

CoreHelper.Log($"Attribute: {attribute.Value}"); // outputs 1.0 due to limitation

// this attribute wasn't registered before-hand. Running this method without an attribute registered registers an attribute and returns a new attribute, however the attribute will have the default min / max values.
var newAttribute = Example.Current.chatBubble.GetAttribute("NEW_ATTRIBUTE");
newAttribute.Value = 1.0;

CoreHelper.Log($"New Attribute: {newAttribute.Value}");

```