An XML file can be used to add or delete troop upgrade targets for any troop, provided both troops exist and the right module is loaded.

## Setup
All XML files used by this mod need to be in the CustomTroopUpgradesData directory of your module folder, as this mod only loads data from that folder. **Do not specify XML files in SubModule.xml as this mod automatically searches for all active mods for the CustomTroopUpgradesData folder and its contents.**

So this might be your directory:
```
<YourModule>
|-<other folders, e.g. bin, ModuleData>
|-CustomTroopUpgradesData
```

Barring format-breaking changes, the XML method should work every update. It will do nothing without this mod, either, but that is fine.

## Format
The root node of the XML file must be a `CustomTroopUpgrades` node:
```xml
<CustomTroopUpgrades Module="SturgianArmyReDone">
```
Attributes:
* `Module` (optional): Specifies the module that needs to be loaded before this `CustomTroopUpgrades` set can be used. Defaults to `SandBoxCore` if not specified. **It is recommended that you specify this attribute unless you are modifying the upgrade paths of vanilla units only.**

Within a `CustomTroopUpgrades` node, you can specify the each `CustomTroopUpgrade` that needs to be added or deleted:
```xml
<CustomTroopUpgrade Source="sturgian_warrior" Destination="sturgian_soldier" DeleteUpgradePath="true" />
```
Attributes:
* `Source`: The character whose upgrade paths should be modified.
* `Destination`: The character to whom the `Source` should upgrade to.
* `DeleteUpgradePath` (optional): Specifies if this upgrade path should be deleted instead. Defaults to `false` if not specified, meaning by default this upgrade path will be added if it does not already exist.

## Example
This example XML file, included in the mod, adds upgrades from units obsoleted by Sturgian and Varyag Troop Overhaul to their modded counterparts so that they do not miss out on the upgrades.
```xml
<?xml version="1.0" encoding="utf-8" ?>
<CustomTroopUpgrades Module="SturgianArmyReDone">
  <!-- Sturgian melee -->
  <CustomTroopUpgrade Source="sturgian_warrior" Destination="sturgian_soldier" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_warrior" Destination="sturgian_warrior_new" />

  <CustomTroopUpgrade Source="sturgian_soldier" Destination="sturgian_spearman" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_soldier" Destination="sturgian_berzerker" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_soldier" Destination="sturgian_soldier_new" />

  <CustomTroopUpgrade Source="sturgian_spearman" Destination="sturgian_shock_troop" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_spearman" Destination="sturgian_veteran_warrior" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_spearman" Destination="sturgian_spearman_new" />
  
  <CustomTroopUpgrade Source="sturgian_shock_troop" Destination="sturgian_shock_troop_new" />
  
  <CustomTroopUpgrade Source="sturgian_veteran_warrior" Destination="sturgian_veteran_warrior_new" />

  <CustomTroopUpgrade Source="sturgian_berzerker" Destination="sturgian_ulfhednar" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_berzerker" Destination="sturgian_berzerker_new" />

  <CustomTroopUpgrade Source="sturgian_ulfhednar" Destination="sturgian_ulfhednar_new" />

  <!-- Sturgian ranged -->
  <CustomTroopUpgrade Source="sturgian_woodsman" Destination="sturgian_brigand" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_woodsman" Destination="sturgian_hunter" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_woodsman" Destination="sturgian_woodsman_new" />

  <CustomTroopUpgrade Source="sturgian_hunter" Destination="sturgian_archer" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_hunter" Destination="sturgian_hunter_new" />

  <CustomTroopUpgrade Source="sturgian_archer" Destination="sturgian_veteran_bowman" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_archer" Destination="sturgian_archer_new" />
  
  <CustomTroopUpgrade Source="sturgian_veteran_bowman" Destination="sturgian_veteran_bowman_new" />

  <CustomTroopUpgrade Source="sturgian_brigand" Destination="sturgian_hardened_brigand" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_brigand" Destination="sturgian_brigand_new" />

  <CustomTroopUpgrade Source="sturgian_hardened_brigand" Destination="sturgian_horse_raider" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_hardened_brigand" Destination="sturgian_hardened_brigand_new" />

  <CustomTroopUpgrade Source="sturgian_horse_raider" Destination="sturgian_horse_raider_new" />

  <!-- Warrior sons and varyags -->
  <CustomTroopUpgrade Source="varyag" Destination="vayrag_veteran" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="varyag" Destination="varyag_new" />
  
  <CustomTroopUpgrade Source="vayrag_veteran" Destination="druzhinnik" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="vayrag_veteran" Destination="vayrag_veteran_new" />

  <CustomTroopUpgrade Source="druzhinnik" Destination="druzhinnik_champion" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="druzhinnik" Destination="varyag_champion" />
  
  <CustomTroopUpgrade Source="druzhinnik_champion" Destination="varyag_huskarl" />
</CustomTroopUpgrades>
```
P.S. I strongly recommend Sturgian and Varyag Troop Overhaul. It's found here: https://www.nexusmods.com/mountandblade2bannerlord/mods/63