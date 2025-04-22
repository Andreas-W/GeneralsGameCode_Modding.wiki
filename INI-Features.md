# Object Modules

## New Module: ProductionTimeModiferUpgrade

This works just like CostModiferUpgrade (Oil Refinery) to apply a global production time reduction for the given KindOf
example:

`Behavior = ProductionTimeModifierUpgrade ModuleTag_123`
  `TriggeredBy = Upgrade_CostReduction  ; entry from upgrade.ini`
  `EffectKindOf = VEHICLE  ; Units with this KindOf will be affected`
  `Percentage = -20%  ; amount that build time will be reduced`
`End`


Notes:
- Does not stack with other bonus with the same value.
- Does stack with bonus with different value.

## Laser Improvements

### LaserUpdate
New parameters are added to allow the laser to grow/shrink or fade in/out
* `BeamFadeInDuration = 0` - (time in ms. Alpha scalar is linear interpolated from 0 to 1 over the given time at the start.)
* `BeamFadeOutDuration = 0`  - (time in ms. Alpha scalar is linear interpolated from 1 to 0 at the end of the beam's lifetime. Requires LifetimeUpdate)
* `BeamGrowDuration = 0` - (time in ms. Beam width is linear interpolated from 0 to 1 over the given time at the start.)
* `BeamShrinkDuration = 0` - (time in ms. Beam width is linear interpolated from 1 to 0 at the end of the beam's lifetime. Requires LifetimeUpdate)

### W3DLaserDraw
Added parameters to specify grid animation. Currently only a 1xn grid is allowed (i.e. multiple columns) to work together with scrollRate.
* `TextureGridTotalColumns = 1` - (total number of columns in the texture)
* `TextureGridColumns = 1` - (actual number of columns used for the animation)

Note: Usually both numbers would be the same. But having separate numbers allows to use an odd number of frames and still keep proper DDS texture sizes. E.g. you have a texture width of 512, with 8 frames of 64. But you only want 7 frames, so you can set TextureGridTotalColumns=8 and TextureGridColumns=7.

# Weapon.ini

## Scatter Target Improvements
Added new weapon parameters to tweak ScatterTargets

* `ScatterTargetAligned = No` - (Aligns target pattern with the firing unit. Default = No)

* `ScatterTargetRandomOrder = Yes` - (Use target points random or linear order. Default = Yes)

* `ScatterTargetRandomAngle = No` - (Use a random angle for the target pattern. Default = No)

* `ScatterTargetMinScalar = 0` - (if > 0, the target scalar will be linearly scaled between min and max weapon range; ScatterTargetMinScalar defines the scalar at minimum range, while ScatterTargetScalar defines the value at maxium range.)

These features can be used to e.g. fire a laser in a line, or create strafing runs for aircraft, by using a linear pattern with ScatterTargetAligned=Yes and ScatterTargetRandomOrder=No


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
