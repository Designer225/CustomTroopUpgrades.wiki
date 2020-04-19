Custom troop upgrade paths can be specified in code. This one is a bit more experimental, so use the [XML method](https://github.com/Designer225/CustomTroopUpgrades/wiki/XML-Documentation) for stability.

## Setup
Reference CustomTroopUpgrades.dll in your module project. Then, either include it in your module's bin/Win64_Shipping_Client folder, or add `CustomTroopUpgrades` as your module dependency. **Loading the DLL as a sub-module in theory should not cause problems with the original mod or other mods that do the same, but as precautions please don't.**

**Note:** both methods have their benefits and drawbacks.
* On the one hand, adding this mod as your dependency allows your mod to not have to include `CustomTroopUpgrades.dll` every build, but complications might arise if the assembly has its version number updated, and depending on how you wrote your code, your DLLs might not work if this mod is not loaded.
* On the other hand, including the assembly every build avoids both of that, but complications might arise from having multiple copies (and possibly versions) of the assembly loaded at once.

With these in mind, it is recommended that you do the [XML method](https://github.com/Designer225/CustomTroopUpgrades/wiki/XML-Documentation) instead, as barring major code changes that break existing formats, that should work every update, and simply does nothing if this mod is not loaded.

## Usage
All classes can be found in the `CustomTroopUpgrades` namespace.
* [CustomTroopUpgradeOperation](#customtroopupgradeoperation-class) (below) - 
Represents a custom troop upgrade path that may be added or deleted.
* [CustomTroopUpgrades](#customtroopupgrades-class) - Represents a set of custom troop upgrades that are applied when a specific module is loaded.
* [CustomTroopUpgradesCore](#customtroopupgradescore-class) - The entry point for the mod, containing a function that can be used to load your `CustomTroopUpgrades`.

To use, construct several instances of `CustomTroopUpgradeOperation` using the IDs of the `CharacterObject`s you want to use to create upgrade paths that needs to be added or deleted. Then, create a `CustomTroopUpgrades` instance using those `CustomTroopUpgradeOperation` instances as well as the ID of the module that needs to be loaded before your changes can take effect. Finally, call `CustomTroopUpgradesCore.ApplyOperations` with the resulting `CustomTroopUpgrades` instance as parameter to make the changes, assuming the module with the id in `CustomTroopUpgrades.Module` property is active.

## CustomTroopUpgradeOperation class
Represents a custom troop upgrade path that may be added or deleted.
```csharp
public class CustomTroopUpgradeOperation
{   
    // Constructs a CustomTroopUpgradeOperation.
    public CustomTroopUpgradeOperation(string src, string dest, bool delete = false);

    // The character whose upgrade paths should be modified.
    [XmlAttribute]
    public string Source { get; set; }

    // The character to whom the `Source` should upgrade to.
    [XmlAttribute]
    public string Destination { get; set; }

    // Specifies if this upgrade path should be deleted instead.
    [XmlAttribute(DataType = "boolean")]
    [DefaultValue(false)]
    public bool DeleteUpgradePath { get; set; }
}
```
### Constructor
```csharp
public CustomTroopUpgradeOperation(string src, string dest, bool delete = false)
```
Constructs a `CustomTroopUpgradeOperation`.

Parameters:
* `src` - The ID of the character whose upgrade paths should be modified. Maps to `Source`.
* `dest` - The ID of the character to whom the `Source` should upgrade to. Maps to `Destination`.
* `delete` (optional) - Specifies if this upgrade path should be deleted instead. Defaults to `false` if not specified, meaning by default this upgrade path will be added if it does not already exist. Maps to `DeleteUpgradePath`.

### Properties
```csharp
[XmlAttribute]
public string Source { get; set; }
```
The ID of the character whose upgrade paths should be modified.

```csharp
[XmlAttribute]
public string Destination { get; set; }
```
The ID of the character to whom the `Source` should upgrade to.

```csharp
[XmlAttribute(DataType = "boolean")]
[DefaultValue(false)]
public bool DeleteUpgradePath { get; set; }
```
Specifies if this upgrade path should be deleted instead.

## CustomTroopUpgrades class
Represents a set of custom troop upgrades that are applied when a specific module is loaded.
```csharp
public class CustomTroopUpgrades
{
    // Constructs a CustomTroopUpgrades set.
    public CustomTroopUpgrades(string module = "SandBoxCore", params CustomTroopUpgradeOperation[] ctuOps);

    // The ID of the module that needs to be loaded this `CustomTroopUpgrades` set can be used.
    [XmlAttribute]
    [DefaultValue("SandBoxCore")]
    public string Module { get; set; }

    // The array that contains all instances of CustomTroopUpgradeOperation.
    [XmlElement("CustomTroopUpgrade")]
    public CustomTroopUpgradeOperation[] CustomTroopUpgradeOps { get; set; }
}
```
### Constructor
```csharp
public CustomTroopUpgrades(string module = "SandBoxCore", params CustomTroopUpgradeOperation[] ctuOps)
```
Constructs a `CustomTroopUpgrades` set.

Parameters:
* `module` (optional) - Specifies the module that needs to be loaded before this `CustomTroopUpgrades` set can be used. Defaults to `SandBoxCore` if not specified. **It is recommended that you specify this attribute unless you are modifying the upgrade paths of vanilla units only.** Maps to `Module`.
* `ctuOps` - The array that contains all instances of CustomTroopUpgradeOperation. Can be passed as a variable number of `CustomTroopUpgradeOperation`s.

### Properties
```csharp
[XmlAttribute]
public public string Module { get; set; }
```
The ID of the module that needs to be loaded this `CustomTroopUpgrades` set can be used.

```csharp
[XmlElement("CustomTroopUpgrade")]
public CustomTroopUpgradeOperation[] CustomTroopUpgradeOps { get; set; }
```
The array that contains all instances of CustomTroopUpgradeOperation.

## CustomTroopUpgradesCore class
The entry point for the mod, containing a function that can be used to load your `CustomTroopUpgrades`.
```csharp
public class CustomTroopUpgradesCore : MBSubModuleBase
{
    // The path to the Modules folder of the game.
    public static string ModulesPath { get; private set; }

    // A list of all modules currently active. Only filled after OnGameInitializationFinished() is called.
    public static List<ModuleInfo> Modules { get; private set; }

    // This is called when the game first finished initialization.
    // This should never be called by anything other than the game itself.
    public override void OnGameInitializationFinished(Game game);

    // Applies a set of CustomTroopUpgrades, provided the module specified by CustomTroopUpgrades.Module is loaded.
    public static void ApplyOperations(CustomTroopUpgrades upgrades, Game g = null);
}
```
### Properties
```csharp
public static string ModulesPath { get; private set; }
```
The path to the Modules folder of the game (usually `%gamedir%\Modules`).

```csharp
public static List<ModuleInfo> Modules { get; private set; }
```
A list of all modules currently active. Only filled after OnGameInitializationFinished() is called. It is recommended that you call `TaleWorlds.Engine.Utilities.GetModuleNames()` and use the result to create `ModuleInfo`s instead, as it is not clear by which order the game loads submodules.

### Functions
```csharp
public override void OnGameInitializationFinished(Game game)
```
This is called when the game first finished initialization. This should never be called by anything other than the game itself.

Parameters:
* `game` - The current `Game` that has finished initialization.

```csharp
public static void ApplyOperations(CustomTroopUpgrades upgrades, Game g = null)
```
Applies a set of `CustomTroopUpgrades`, provided the module specified by the `CustomTroopUpgrades.Module` property is loaded.

Parameters:
* `upgrades` - The set of `CustomTroopUpgrades` to be applied.
* `g` (optional) - The game with which the `CustomTroopUpgrades` are to be applied. Defaults to the current game (`Game.Current`) if left `null`.