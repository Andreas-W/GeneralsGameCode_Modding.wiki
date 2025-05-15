# Enums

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

# Object Improvements

## WeaponSet
Added new parameter to an object's WeaponSet definition
* `WeaponReloadSharedAcrossSets = No` - If a unit switched between weaponset, it's reload time and ammo count (in percent) will be kept. For instance Migs will not reload in air when they get BlackNapalm. 

### AutoChooseSources
Added new types for AutoChooseSources

* `SYNC_TO_PRIMARY` - This weapon slot cannot fire on its own, but will be fired whenever PRIMARY is fired.
* `SYNC_TO_SECONDARY` - This weapon slot cannot fire on its own, but will be fired whenever SECONDARY is fired.
* `SYNC_TO_TERTIARY` - This weapon slot cannot fire on its own, but will be fired whenever TERTIARY is fired.

Syncs a weapon slot to another. The weapon slot cannot be used except when it's parent weapon is fired. This ignores all conditions and checks of the synced weapon.

Example:
```
Weapon = PRIMARY MainWeapon
Weapon = SECONDARY SyncedWeapon
AutoChooseSources = SECONDARY SYNC_TO_PRIMARY
```
In this example, the secondary weapon SyncedWeapon will not be used on its own. Whenever the unit attacks with its primary MainWeapon, the secondary weapon will be fired as well. This can be used for Aircraft to reliably fire multiple weapons on each attack.


## AmmoPips style

Added options to customize Ammo Pips, e.g. for Aircraft with a very large clip size.

Added a new parameter for object definitions:

* `AmmoPipsStyle = DEFAULT` - (Change the unit's display style for ammo pips to one of these:)
  - `DEFAULT` - default ZH style; 1 yellow pip symbol for each shot.
  - `PERCENTAGE_BAR` - display a yellow bar similar to the health bar, showing the ammo count in percent.
  - `SINGLE` - default ZH pip visuals, but only show a single symbol regardless of clip size. Ammo count is displayed via fading yellow color.

Note: This parameter might be moved to individual weapons in the future, to allow displaying ammo pips for multiple weapon slots at once.

# Object Modules

## WeaponSetUpgrade
Added new parameters for WeaponSetUpgrade
* `WeaponSetFlag = <WeaponSetFlag>` - define which Weaponset to enable (default = PLAYER_UPGRADE)
* `WeaponSetFlagsToClear = <WeaponSetFlag1> <WeaponSetFlag2> ..` - define which Weaponsets to disable
* `NeedsParkedAircraft = No` - Units with JetAIUpdate need to be parked in hangar to research this upgrade

**Notes:**
WeaponSetFlagsToClear can be used to switch between WeaponSets using multiple upgrades.
example:

```
  Behavior = WeaponSetUpgrade ModuleTag_04a
    WeaponSetFlag = PLAYER_UPGRADE
    WeaponSetFlagsToClear = PLAYER_UPGRADE2 PLAYER_UPGRADE3
    TriggeredBy = Upgrade_GLAWorkerFakeCommandSet
    RemovesUpgrades = Upgrade_GLAWorkerRealCommandSet Upgrade_GLAWorkerFakeCommandSet Test_Upgrade_DummyToggle
  End
  
  Behavior = WeaponSetUpgrade ModuleTag_04b
    WeaponSetFlag = PLAYER_UPGRADE2
    WeaponSetFlagsToClear = PLAYER_UPGRADE PLAYER_UPGRADE3
    TriggeredBy = Upgrade_GLAWorkerRealCommandSet
    RemovesUpgrades = Upgrade_GLAWorkerRealCommandSet Upgrade_GLAWorkerFakeCommandSet Test_Upgrade_DummyToggle
  End
  
  Behavior = WeaponSetUpgrade ModuleTag_04c
    WeaponSetFlag = PLAYER_UPGRADE3
    WeaponSetFlagsToClear = PLAYER_UPGRADE PLAYER_UPGRADE2
    TriggeredBy = Test_Upgrade_DummyToggle
    RemovesUpgrades = Upgrade_GLAWorkerRealCommandSet Upgrade_GLAWorkerFakeCommandSet Test_Upgrade_DummyToggle
  End
```
You can combine this with NeedsParkedAircraft to allow Jets to switch their ammo type when parked using multiple object upgrades.


## ArmorUpgrade
Added new parameters for ArmorUpgrade
* `ArmorSetFlag = <ArmorSetFlag>` - define which Armorset to enable (default = PLAYER_UPGRADE)
* `ArmorSetFlagsToClear = <ArmorSetFlag1> <ArmorSetFlag2> ..` - define which ArmorSets to disable

**Notes:**
ArmorSetFlagsToClear can be used to switch between ArmorSets using multiple upgrades (see WeaponSetUpgrade).

## LocomotorSetUpgrade
Added new parameter for LocomotorSetUpgrade
* `EnableUpgrade = No` - (if 'Yes' (default),  locomotor is switched to SET_NORMAL_UPGRADED; if 'No' locomotor is switched back to SET_NORMAL)

**Notes:**
This only allows for a single locomotor upgrade, but it can be toggled on/off with multiple upgrades. Freely selecting Locomotor sets might be added as well in the future, but there are currently some issues, as they wouldn't be persistent in some cases.

## MaxHealthUpgrade

Added new parameter for MaxHealthUpgrade

* `MultiplyMaxHealth = 1.0` - (multiplier on the unit's current HP; default = 1.0 -> no change.)

**Notes:**
* It is recommended to change all health upgrades to multiplicative as they will not be affected by other HP changes like veterancy, and can be freely stacked (and even reversed).
* You can still use AddMaxHealth for additive boni, and could even combine it with MultiplyMaxHealth. The formula is `NewHP = (CurrentHP * MultiplyMaxHealth) + AddMaxHealth`.

## ArmorDamageScalarUpdate (New)

This module was designed for a temporary armor buff ability. The module will apply a damage/armor scale value to every unit in the area for the given amount of time. In addition, various visual effects can be added.

example:
```
Behavior = ArmorDamageScalarUpdate ModuleTag_01
    AllowedAffectKindOf = VEHICLE STRUCTURE  ; (required; any object matching *any* of these KindOfs is a valid target)
    ForbiddenAffectKindOf = INFANTRY  ; (optional; any object matching *any* of these KindOfs is an invalid target)
    AffectsTargets = ALLIES NEUTRALS  ; (required; any combination of ALLIES, NEUTRALS, ENEMIES)
    AffectAirborne = Yes   ; (default = Yes; Should this affect units currently in the air) 
    BonusDuration = 10000     ; (required; How long effect lasts, in ms)
    BonusRange = 100     ; (required; Radius of the effect)
    ArmorDamageScalar = 0.9;   ; (default = 1.0; damage scalar to apply; 1.0 = no effect; 0.5 = takes half damage; 2.0 = takes double damage; min = 0.01)
    EffectParticleSystem = <entry from particlesystem.ini>  ; (optional; apply particlesystem to affected objects. SystemLifeTime is scaled automatically. If VolumeType = BOX, the size will be changed to the object's geometry.)
    OverrideDamageFX = <entry from damageFX.ini> ; (optional; change the object's DamageFX to this entry over the duration)
    ScaleParticleSystem = Yes  ; (default = No; If enabled, the particle system's spawn rate will be adjusted for the object's size)
    ApplyColorTint = Yes  ; (default = No; Apply a dark red color tint to the objects for the duration)
End
```
**Notes:**
- This module is designed to be put on a dummy object marker, like for EmergencyRepair or Frenzy.
- To correctly track the objects over the duration, the marker object needs to stay alive for the duration.
Lifetime is tracked in the module itself. You do not need to add a lifetimeupdate as well. If the object is killed earlier, the effect will be removed from all units.
- The effect is applied once at the beginning. Objects leaving or entering the radius later will not get the effect.
- The module can be used to apply a damage increase to enemy units (i.e. lower their armor)

## ProductionTimeModiferUpgrade (New)

This works just like CostModiferUpgrade (Oil Refinery) to apply a global production time reduction for the given KindOf
example:

```
Behavior = ProductionTimeModifierUpgrade ModuleTag_123
  TriggeredBy = Upgrade_CostReduction  ; entry from upgrade.ini
  EffectKindOf = VEHICLE  ; Units with this KindOf will be affected
  Percentage = -20%  ; amount that build time will be reduced
End
```

**Notes:**
- Does not stack with other bonus with the same value.
- Does stack with bonus with different value.

## ExperienceScalarUpgrade

Added new parameter to modify XP value of a unit (i.e. XP that is gained for the enemy when the unit is killed)
* `AddXPValueScalar = 0.0` - Additive modifier for XP value scalar. I.e.: XPValueNew = XPValueOld * (1.0 + AddXPValueScalar).


## Laser Improvements

### LaserUpdate
New parameters are added to allow the laser to grow/shrink or fade in/out
* `BeamFadeInDuration = 0` - (time in ms. Alpha scalar is linear interpolated from 0 to 1 over the given time at the start.)
* `BeamFadeOutDuration = 0`  - (time in ms. Alpha scalar is linear interpolated from 1 to 0 at the end of the beam's lifetime. Requires LifetimeUpdate)
* `BeamGrowDuration = 0` - (time in ms. Beam width is linear interpolated from 0 to 1 over the given time at the start.)
* `BeamShrinkDuration = 0` - (time in ms. Beam width is linear interpolated from 1 to 0 at the end of the beam's lifetime. Requires LifetimeUpdate)
* `UseMultiLaserDraw = No` - (This flag is needed, if a Laser object has multiple LaserDraw modules, to correctly update all of them)

### W3DLaserDraw
Added parameters to specify grid animation. Currently only a 1xn grid is allowed (i.e. multiple columns) to work together with scrollRate.
* `TextureGridTotalColumns = 1` - (total number of columns in the texture)
* `TextureGridColumns = 1` - (actual number of columns used for the animation)

Note: Usually both numbers would be the same. But having separate numbers allows to use an odd number of frames and still keep proper DDS texture sizes. E.g. you have a texture width of 512, with 8 frames of 64. But you only want 7 frames, so you can set TextureGridTotalColumns=8 and TextureGridColumns=7.

## ScatterShotUpdate (New)

New module intended for weapon projectiles, to allow scattering in mid air and fire multiple shots to targets within range.

Parameters:
* `Weapon` = <entry from weapon.ini> - (The weapon to be fired at targets.)
* `NumShots` = <integer> - (default = 0; number of shots to fire)
* `TargetSearchRadius` = <decimal> - (default = 0; range around the weapon's target location or object that we look for targets)
* `TargetMinRadius` = <decimal> - (default = 0; minimum range targets need to be away from the original target)
* `MaxShotsPerTarget` = <integer> - (default = 0; How many shots to fire at *each* target. 0 = randomly attack ground only; 1 = attack each target once; >1 when each target was attacked once, start from the beginning)
* `PreferSimilarTargets` = <bool> - (default = No; Choose air or ground targets similar to the main target object. I.e. if we attack an air unit, all targets will be picked from air units first)
* `PreferNearestTargets` = <bool> - (default = No; Prefer targets closest to the original target; Otherwise choose randomly)
* `NoTargetsScatterRadius` = <decimal> - (default = 0; If not targets were found/picked, use this random scatter radius to attack the ground)
* `AttackGroundWhenNoTargets` = <bool> - (default = yes; If Yes, when we run out of targets, fire randomly at the ground; If No, do not fire.)
* `TriggerDistanceToTarget` = <real> - (default = 0; How close the projectile needs to be to the target to trigger the scatter shot.)
* `TriggerLifetime` = <integer> - (default = 0; How long after the projectile was created to trigger the scatter shot. 0 = no limit.)
* `TriggerOnImpact` = <bool> - (default = No; Trigger scatter shot on projectile impact.)
* `TriggerInstantly` = <bool> - (default = No; Trigger scatter shot instantly after the projectile was created)
* `StayAliveAfterTrigger` = <bool> - (default = No; The original weapon's projectile will stay alive after the scatter shot was triggered.)
* `TriggeredDeathType` = <DeathType> - (default = NORMAL; The death type to use for the projectile object when the scatter shot is triggered.)
* `ScatterFX` = <FXList> - (default = None; entry from FXList.ini to play when scatter shot is triggered.)

**Notes:**
- The weapon used for the scatter shot needs to have a clip size large enough to fire all shots.
- When picking targets for the scatter shots, they need to be viable targets for the weapon's damage type.
- When the original weapon targets an object, that original target will always be picked to fire a scatter weapon at.
- This module can be used on non-projectile objects as well (using lifetime or instant triggers), e.g. to create an object that fires at multiple units in range simultaneously

## Contain Modules

Added new features for all contain modules. WeaponBonus types that are passed to passengers can now be configured.

* `PassengerWeaponBonusList = <BONUS1> <BONUS2>` - (provide a list of WeaponBonus types that will be applied to the contained objects)

Default values:
- GarrisonContain: GARRISONED
- TransportContain: CONTAINED

Setting `PassengerWeaponBonusList = None` will override the default value.

Note: HelixContain grants GARRISONED to its passengers in vanilla ZH. This is changed to CONTAINED. To restore vanilla behaviour you will need to manually set the bonus here.


# Weapon.ini

## Scatter Target Improvements
Added new weapon parameters to tweak ScatterTargets

* `ScatterTargetAligned = No` - (Aligns target pattern with the firing unit. Default = No)

* `ScatterTargetRandomOrder = Yes` - (Use target points random or linear order. Default = Yes)

* `ScatterTargetRandomAngle = No` - (Use a random angle for the target pattern. Default = No)

* `ScatterTargetMinScalar = 0` - (if > 0, the target scalar will be linearly scaled between min and max weapon range; ScatterTargetMinScalar defines the scalar at minimum range, while ScatterTargetScalar defines the value at maxium range.)

* `ScatterTargetCenteredAtShooter = No` - (Scatter target coordinates will be used relative to the shooter's position instead of the target, i.e. the firing unit is considered to be at 0/0)

* `ScatterTargetResetTime = 0` (Duration in msec; Scatter targets will be reset after the unit is not firing for this amount of time)

These features can be used to e.g. fire a laser in a line, or create strafing runs for aircraft, by using a linear pattern with ScatterTargetAligned=Yes and ScatterTargetRandomOrder=No

** Examples: **
```
  Behavior = ScatterShotUpdate ModuleTag_Scatter
    Weapon = TomahawkMissileScatterWeapon    ; simple guided rocket weapon
    NumShots = 5
    TargetSearchRadius = 120.0    ; Pick targets in 120 range
    NoTargetsScatterRadius = 60.0   ; If no targets, scatter randomly in 60 radius
    MaxShotsPerTarget = 1       ; Fire at each targets once. If we have more than 5 targets, hit the ground randomly
    TriggerDistanceToTarget = 150.0   ; Trigger at this distance to target
  End
```

## Pre Attack FX
Added new weapon parameters to define FXList that is played on PreAttack

* `PreAttackFX = <FXListEntry>` - (FXList entry; played when PRE_ATTACK starts. Default = None)
* `VeterancyPreAttackFX = [VETERAN | ELITE | HEROIC] <FXListEntry>` - (Veterancy level and FXList entry. played when PRE_ATTACK starts. Default = None)
* `PreAttackFXDelay` = 200 - (Minimal delay in ms when PreAttack FX can be played again. In some situations, e.g. when following a moving target, PreAttack state can be entered repeatedly and this avoids spamming the FX. Default = 200)

Notes:
- FXList will be aligned to the object's FireFX bone.
- BulletTracer used in the FX will be aligned to the target.
- TODO: Add flag to spawn FX at object's origin position instead.

## Laser Improvements
Added improvements for lasers.
### Continuous Laser
* `ContinuousLaserLoopTime = 0` - (time in ms. If this is > 0, the laser object will be kept and moved with the next shot, instead of creating a new laser object. Default = 0)

Note: This is can be used for continous laser weapons along with the new fade in/out and grow/shrink parameters in LaserUpdate

### Detonation FX and OCL

* `ProjectileDetonationFX` and `ProjectileDetonationOCL` are now supported for lasers. FX and OCL will be created at the target location.

# Object Creation List

## XP and Weapon Bonus Propagation
Added new parameters to CreateObject entries

* `InheritsWeaponBonus = No` - (Created objects will inherit their current weapon bonus from their caller. This allows delayed weapon explosions to properly use the parent object's upgrades and veterancy.)
* `ExperienceSinkForCaller = No` - (Any experience gained by the created object will be propagated to it's caller. This allows objects created by weapon's detonation OCL, like FireFields to gain XP for the shooter.)