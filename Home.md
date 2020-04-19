Welcome to the Custom Troop Upgrades wiki! This page will help you in how to use this mod.

Example here: https://github.com/Designer225/CustomTroopUpgrades/wiki/Example

## Overview
On first glance, Custom Troop Upgrades allows you to specify troop upgrade paths to be added. And it does that. But it also allows you to delete the same specified troop paths! And all without having to touch troop XML files.

And more importantly, the mod checks through all currently active modules (including itself) to make sure the changes do not get applied unless the modules that are required for the changes to take effect are loaded.

## Setup
All XML files used by this mod need to be in the CustomTroopUpgradesData directory of your module folder, as this mod only loads data from that folder. **Do not specify these XML files in SubModule.xml as this mod automatically searches for all active mods for the CustomTroopUpgradesData folder and its contents.**

So this might be your local file system:
```
<YourModule>
|-SubModule.xml
|-<other folders, e.g. bin, ModuleData>
|-CustomTroopUpgradesData
  |-<your troop upgrade config files here, all XMLs>
```

Barring format-breaking changes, the XML configs should work every update. They will do nothing without this mod, but that is fine.

## Format
### CustomTroopUpgrades 
The root node of the XML file must be a `CustomTroopUpgrades` node, which indicates the start of a Custom Troop Upgrade config:
```xml
<CustomTroopUpgrades Priority="1000">
</CustomTroopUpgrades>
```
Attributes:
* `Priority` (optional): This dictates when the configs in the XML are loaded. A _lower_ priority causes the config file to load earlier. Default is 1000. Specify a higher value for things such as compatibility patches.

**Note: the mod loads configs first by `Priority`, then by the contents of `DependentModules` (see below). So if two configs have the same priority, the config with more dependent modules will load later than the other one. If both have the same number of modules, then the config whose DependentModule IDs are "ahead" of those of the other (see [String.CompareTo](https://docs.microsoft.com/en-us/dotnet/api/system.string.compareto) function at MS Docs) will load earlier. This might cause issues with compatibility patches; for that reason, you should specify a `Priority` value for compatibility patches and related things.**

Within a `CustomTroopUpgrades` node, there are two sub-nodes: `DependentModules` and `CustomTroopUpgradeOperations`, both covered below.

### DependentModules
`DependentModules`, as the name suggest, represent modules that need to be loaded before the config can take effect.
```xml
<DependentModules>
  <Module>SturgianArmyReDone</Module>
</DependentModules>
```
Within each `Module` node, specify the module that needs to be loaded before the config can be used.

The mod will always assign `Native`, `SandBoxCore`, `Sandbox`, `StoryMode`, and `CustomBattle` as dependent modules, even if they are not specified in the config. **It is recommended that you specify other dependent modules unless you are only modifying the upgrade paths of vanilla units.**

### CustomTroopUpgradeOperations
`CustomTroopUpgradeOperations` represents a list of patches for the mod to perform in order to add or remove troop upgrade paths.
```xml
<CustomTroopUpgradeOperations>
  <CustomTroopUpgrade Source="sturgian_warrior" Destination="sturgian_soldier" DeleteUpgradePath="true" />
</CustomTroopUpgradeOperations>
```
Each `CustomTroopUpgrade` is used by the mod to either add a new upgrade path, assuming the upgrade does not already exist, or delete an existing one.

Attributes for `CustomTroopUpgrade`:
* `Source`: The character whose upgrade paths should be modified.
* `Destination`: The character to whom the `Source` should upgrade to.
* `DeleteUpgradePath` (optional): Specifies if this upgrade path should be deleted instead. Defaults to `false` if not specified, meaning by default this upgrade path will be added if it does not already exist.

## Limitations
* Currently, Bannerlord is limited to only 2 upgrades per troop. Any more than that will crash the game when attempting to access the troop's upgrades from the Party menu. The encyclopedia entry for that troop will also be borked. A workaround is to delete an existing upgrade path for every upgrade path you add, _before_ you add the upgrade.