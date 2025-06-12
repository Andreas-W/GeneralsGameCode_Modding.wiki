# New Enum Values

## Weapon Slots
New weapon slots were added for 8 slots in total
In addition to PRIMARY, SECONDARY, TERTIARY, you can use
* `WEAPON_FOUR`
* `WEAPON_FIVE`
* `WEAPON_SIX`
* `WEAPON_SEVEN`
* `WEAPON_EIGHT`

For conditionstates (e.g. FIRING_A) you can use the letters D-H for the new types.

For Stealth forbidden conditions, you can use "FIRING_WEAPON_FOUR", etc.

For synced weapons (AutoChooseSources) you can use "SYNC_TO_WEAPON_FOUR", etc.

## ArmorSetFlags
Added new ArmorSetFlags:

* `PLAYER_UPGRADE2`
* `PLAYER_UPGRADE3`
* `PLAYER_UPGRADE4`

## WeaponSetFlags
Added new WeaponSetFlags that can be manually used for upgrades:

* `PLAYER_UPGRADE2`
* `PLAYER_UPGRADE3`
* `PLAYER_UPGRADE4`
(Note: There will be more in the future)

Added new WeaponSetFlags for specific conditions:

* `GARRISONED` - If a unit has a weaponset with this flag, it will be chosen when the unit is garrisoned inside a structure
* `CONTAINED` - If a unit has a weaponset with this flag, it will be chosen when the unit is contained inside a transport

## ConditionStates
For each new WeaponSetFlag there is a corresponding ConditionState

* `WEAPONSET_PLAYER_UPGRADE2`
* `WEAPONSET_PLAYER_UPGRADE3`
* `WEAPONSET_PLAYER_UPGRADE4`

## WeaponBonus types

Added new WeaponBonus types for the following conditions:

* `CONTAINED` - this bonus is applied to passengers in TransportContain (similar to GARRISONED)

Bonus values can be defined in GameData.ini (no bonus by default). Example:

`WeaponBonus = CONTAINED RANGE 125%`

# New Enum Types

## TintStatus Types
TintStatus is used to define color tint effects for various game mechanics (e.g. Frenzy).
Most entries are unused by default.

The colors for each type can be defined in in GameData.ini. The TintStatus types that are used in vanilla ZH have their default values hardcoded, but they can be overriden in GameData.ini.

Values:
* `DISABLED` - Used for Disabled units
* `IRRADIATED`
* `POISONED`
* `GAINING_SUBDUAL_DAMAGE` - Used for units being disabled
* `FRENZY` - Used for Frenzy
* `SHIELDED`
* `DEMORALIZED`
* `BOOST`
* `EXTRA1`
* `EXTRA2`
* `EXTRA3`
* `EXTRA4`
* `EXTRA5`
* `EXTRA6`
* `EXTRA7`
* `EXTRA8`


