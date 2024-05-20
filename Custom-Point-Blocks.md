# Custom Point Blocks
In this section I will be showing you how to make your own custom point blocks and give them to the players. For this example, I will be giving the player points whenever they pick up a jetpack
### 1) Creating a custom point block
Make a static field in your plugin startup class to hold the id of your point block
```csharp
public static int jetpackPickupPointBlockId;
```
Then, somewhere in the awake function call this function:<br/>
`CreateCustomPoint(name, width, color, alwaysAward)`

| variable    | type   | description                                                                             |
|-------------|--------|-----------------------------------------------------------------------------------------|
| name        | string | the name that shows up when a player gets a point                                       |
| width       | float  | how many points you get for this pointblock (for example coins give you 0.6 by default) |
| color       | Color  | the color of your point block                                                           |
| alwaysAward | bool   | whether the points get always awarded, even if all players finish                       |

it returns the id of your new pointBlock which you should store in the previously created static field

for example
```csharp
string name = "Jetpack";
float width = LTKConfigurationMod.JetpackPoints.Value; // It's a good idea to allow the user to choose how many points they will get with a config
Color color = new Color(200/255, 100/255, 169/255);
bool alwaysAward = false;
jetpackPickupPointBlockId = LTKLib.LTKLibMod.CreateCustomPoint(name, width, color, alwaysAward);
```

### 2) giving the player your custom point block
to give the player points, call this function:<br/>
`GiveCustomPoint(id, characterNetworkNumber)`

| variable               | type | description                                                        |
|------------------------|------|--------------------------------------------------------------------|
| id                     | int  | the id of the custom point block you got when you created it       |
| characterNetworkNumber | int  | the network number of the character you want to give the points to |

for example
```csharp
public static void JetpackPickupPostfix(Character chr)
 {
  LTKLib.LTKLibMod.GiveCustomPoint(LTKConfigurationMod.jetpackPickupPointBlockId, chr.networkNumber);
 }
```