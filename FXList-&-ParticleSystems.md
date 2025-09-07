# FXList
*This refers to FXList definitions in FXList.ini* 

## ParticleSystem entries
*This refers to ParticleSystem entries within an FXList definition in FXList.ini*

### Added Alignment Parameters

Note: By default, FXList without "OrientToObject = Yes" will not have their offset aligned to the parent object anymore. This prevents the issue of large effects like Nuke mushroom clouds to be "drifting away".

* `OrientOffset = No` - Restores vanilla behavior by always orienting the Offset to the parent object (not recommended, this mainly exists for compatibility)
* `OrientXY = No` - Like OrientToObject, but keeps the Z axis aligned upwards. Useful for directional impact effects that have an upwards cloud component.

# ParticleSystem
* This refers to ParticleSystem definitions in ParticleSystem.ini*

TBD