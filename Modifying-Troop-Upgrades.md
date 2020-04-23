### CustomTroopUpgradeOperations
`CustomTroopUpgradeOperations` represents a list of patches for the mod to perform in order to add or remove troop upgrade paths.
```xml
<CustomTroopUpgradeOperations>
  <CustomTroopUpgrade Source="sturgian_warrior" Destination="sturgian_soldier" DeleteUpgradePath="true" />
</CustomTroopUpgradeOperations>
```
_The above snippet shows that the upgrade path from `sturgian_warrior` to `sturgian_soldier` is to be deleted._

Each `CustomTroopUpgrade` is used by the mod to either add a new upgrade path, assuming the upgrade does not already exist, or delete an existing one.

Attributes for `CustomTroopUpgrade`:
* `Source`: The character whose upgrade paths should be modified.
* `Destination`: The character to whom the `Source` should upgrade to.
* `DeleteUpgradePath` (optional): Specifies if this upgrade path should be deleted instead. Defaults to `false` if not specified, meaning by default this upgrade path will be added if it does not already exist.

### Load Order
`CustomTroopUpgradeOperations` are loaded after `CustomTroopReplaceOperations`.