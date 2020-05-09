### CustomTroopUpgradeOperations
`CustomTroopUpgradeOperations` represents a list of patches for the mod to perform in order to add, remove, or replace troop upgrade paths.
```xml
<CustomTroopUpgradeOperations>
  <CustomTroopUpgrade Source="sturgian_recruit" Destination="sturgian_warrior" Replaces="sturgian_warrior_new"/>
  <!-- ... -->
  <CustomTroopUpgrade Source="sturgian_warrior_son" Destination="varyag_new" DeleteUpgradePath="true" />
  <CustomTroopUpgrade Source="sturgian_warrior_son" Destination="varyag" />
</CustomTroopUpgradeOperations>
```
_The above snippet shows that the upgrade path from `sturgian_recruit` to `sturgian_warrior_new` is to be replaced with one to `sturgian_warrior`, and the upgrade path from `sturgian_warrior_son` to `varyag_new` be deleted and one from `sturgian_warrior_son` to `varyag` be added._

Each `CustomTroopUpgrade` is used by the mod to either add a new upgrade path, assuming the upgrade does not already exist, or delete or replace an existing one.

Attributes for `CustomTroopUpgrade`:
* `Source`: The character whose upgrade paths should be modified.
* `Destination`: The character to whom the `Source` should upgrade to.
* `Replaces` (optional): Specifies that the upgrade path from `Source` to this character be replaced with one from `Source` to `Destination`. Specifying this attribute will cause the mod to ignore `DeleteUpgradePath`, below.
* `DeleteUpgradePath` (optional): Specifies if this upgrade path should be deleted instead. Defaults to `false` if not specified, meaning by default this upgrade path will be added if it does not already exist. This is ignored if `Replaces`, above, is specified.

### Load Order
`CustomTroopUpgradeOperations` are loaded after `CustomTroopReplaceOperations`.