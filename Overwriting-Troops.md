### CustomTroopReplaceOperations
`CustomTroopReplaceOperations` represents a list of patches for the mod to perform in order to overwrite specific parts of one troop using the information of another.
```xml
<CustomTroopReplaceOperations>
  <CustomTroopReplacement Source="sturgian_warrior_new" Destination="sturgian_warrior" ReplaceFlag="AllFlags" />
</CustomTroopReplaceOperations>
```
_The above snippet shows troop `sturgian_warrior_new` being used to overwrite `sturgian_warrior` with a flag of `AllFlags`, indicating that almost everything about `sturgian_warrior` are to be overwritten._

Each `CustomTroopReplacement` is used by the mod to overwrite certain parts of one troop with relevant information of the other. The information to be overwritten depends on the `ReplaceFlag` attribute.

Note: This does not replace `Destination` unit's `StringID` or `_originCharacterStringID` to avoid breaking the game.

Attributes for `CustomTroopReplacement`:
* `Source`: The character whose upgrade paths should be modified.
* `Destination`: The character to whom the `Source` information should be applied to.
* `ReplaceFlag` (optional): This is used by the mod to determine what parts of `Destination` should be overwritten by the `Source`. Both integers and a string of names of flags are acceptable. The default is `AllFlags`, which indicates that (almost; see notes, above) the entire `Destination` information should be overwritten by the `Source`. 

Both `Source` and `Destination` must be troops defined in troop definition files (e.g. `spnpccharacters.xml`).

#### ReplaceFlag
The mod uses an `int` or a string of names of any of the following constants as a `ReplaceFlag`:
```csharp
AllFlagsZero = 0,
Age = 1,
IsBasicTroop = 1 << 1, // 2
TattooTags = 1 << 2, // 4
IsSoldier = 1 << 3, // 8
IsBasicHero = 1 << 4, // 16
UpgradeTargets = 1 << 5, // 32
UpgradeRequires = 1 << 6, // 64
Culture = 1 << 7, // 128
DefaultGroup = 1 << 8, // 256
BodyProperties = 1 << 9, // 512
FormationPositionPreference = 1 << 10, // 1024
IsFemale = 1 << 11, // 2048
Level = 1 << 12, // 4096
Name = 1 << 13, // 8192
Occupation = 1 << 14, // 16384
Skills = 1 << 15, // 32768
Traits = 1 << 16, // 65536
Feats = 1 << 17, // 131072
HairTags = 1 << 18, // 262144
BeardTags = 1 << 19, // 524288
CivilianTemplate = 1 << 20, // 1048576
BattleTemplate = 1 << 21, // 2097152
Equipments = 1 << 22, // 4194304
IsTemplate = 1 << 23, // 8388608 - includes both is_template and is_child_template
Persona = 1 << 24, // 16777216
```
The mod also defines the following flags as alternatives to a few of the above:
```
Upgrades = UpgradeTargets,
FormationPosition = FormationPositionPreference,
```
The mod also defines the following composite flags in its code:
```csharp
Face = TattooTags | HairTags | BeardTags | BodyProperties, // 786948
AllButUpgrades = /* code omitted but contains all flags except UpgradeTargets */, // 33554399
AllFlags = /* code omitted but contains all flags */ // 33554431
```
The mod uses bitwise AND to check if a combined flag contains certain flags, and therefore take appropriate action, so bitwise operations can be used to combined flags into a larger number.

For example, this excludes troop upgrades:
```csharp
AllFlags ^ UpgradeTargets // 33554431 - 32 = 33554399
```
Consider carefully what information of `Destination` you want to overwrite, because that will help you determine the `ReplaceFlag` of the `CustomTroopReplacement`. That being said, you will usually be using `AllFlags/33554431` or `AllButUpgrades/33554399` (both self-explanatory), depending on your needs. Again, bitwise operations can be used to obtain a combined flag.

If you use a string of names of constants as a `ReplaceFlag`, [it may be a good idea to review how strings are parsed into an `Enum` instance](https://docs.microsoft.com/en-us/dotnet/api/system.enum.tryparse?view=netcore-3.1#System_Enum_TryParse__1_System_String___0__).

### Limitation
If you apply multiple replace operations to a single troop using the information of multiple other ones, you might end up needing a sizable (in file size) troop XML config in your mod's ModuleData folder. 

### Load Order
`CustomTroopReplaceOperations` are loaded before `CustomTroopUpgradeOperations`.