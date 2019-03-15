Before implementing this, consider using https://github.com/Pecius/UnofficialMultiplayerAPI which makes most of this code unnecessary.

Many of the compatibility issues mods have with Zetrith's multiplayer have to do with gizmos and other UI elements. 
The following is a guide showing how you can make your UI elements work without causing desyncs in multiplayer.

Generally you will have some kind of event handling code in your UI element:

```
public class Command_MyCommand : Command_Action
{
	Pawn myPawn;
	public override void ProcessInput(Event ev)
	{
		MyClass.DoSomething(myPawn);
	}
}
```

What you need is for DoSomething() to happen on all clients simultaneously, when any client clicks the button. To do this we register a syncmethod.

To do this, create a dummy Thing with a static function that takes only serialisable arguments, and triggers DoSomething(). I am not 100% sure what is serialisable and what isn't but to be completely safe you can be sure that primitives like strings and numbers will work.

In the example above we want to pass a pawn, so we can use it's ThingID.

```
class MultiplayerSynchroniser : Thing
{
	public static bool IsActive = false;
	public static void SyncDoSomething(string thingID)
	{
		Pawn foundPawn = PawnsFinder.AllMaps_FreeColonists.FirstOrDefault(p => p.ThingID == thingID);
		MyClass.DoSomething(foundPawn);
	}
}
```

Finding the object you need in the game from and id is different depending what you are looking for but the rimworld class Verse.Find is often helpful.

Then we modify our original UI code to call this new sync function instead:

```
public class Command_MyCommand : Command_Action
{
	Pawn myPawn;
	public override void ProcessInput(Event ev)
	{
		if (MultiplayerSynchroniser.IsActive)
		{
			MultiplayerSynchroniser.SyncDoSomething(myPawn);
		}
		else
		{
			MyClass.DoSomething(foundPawn);
		}
	}
}
```

I always add a check to see if the multiplayer mod is installed. The searching from ids is often slow and running a bunch of extra multplayer code when it is not needed seems wrong. On the other hand if your multiplayer code is implemented correctly, it should work without the multiplayer mod so this is up to you.

Once that is set up, we need to register the function to be synchronised. If your mod already uses Harmony, you will have a class where the Harmony instance is created. If not, you will need to get the dll from the Harmony github https://github.com/pardeike/Harmony/releases

Guides on how to set up Harmony are available on the Harmony wiki on the same github project.

Inside the class where harmony is instantiated we add something like the InitMultiplayer() function in the example below:

```
public static class MyHarmonyStuff
{
	public static void Initialise()
	{
		private static HarmonyInstance harmony = HarmonyInstance.Create("some.string.identifier");
		
		//your other harmony code
		
		InitMultiplayer()
	}
	
	public static void InitMultiplayer()
	{
		var Multiplayer = AppDomain.CurrentDomain.GetAssemblies()
			.SingleOrDefault(assembly => assembly.GetName().Name == "Multiplayer");
		if (Multiplayer == null)
		{
			return;
		}
		//This part is not necessary, but it makes it simple to check if multiplayer is installed
		MultiplayerSynchroniser.IsActive = true;
		
		//Patch the Synchandler to add our patch function
		MethodInfo original = AccessTools.Method("Multiplayer.Client.SyncHandlers:Init");
		instance.Patch(original, new HarmonyMethod(SymbolExtensions.GetMethodInfo( 
			() => PatchMultiPlayerSyncMethod())));
	}
	
	private static void PatchMultiPlayerSyncMethod()
	{
		//Call the register function with our sync function as an argument.
		AccessTools.Method("Multiplayer.Client.SyncMethod:Register").Invoke(null, new object[] 
		{ 
			typeof(MultiplayerSynchroniser), 
			nameof(MultiplayerSynchroniser.SyncDoSomething), 
			null 
		});
	}
}
```

There are basically two stages. First you tell harmony to patch additional code into the init function of Multiplayer.Client.SyncHandlers. Into that you pass a function which calls the Register function, with the serialisable dummy function as the argument.

Once this is done the UI Element should be usable in multiplayer without causing a desync.

Thanks to Dubwise of Dub's mods for putting in the hard work to figure this out.