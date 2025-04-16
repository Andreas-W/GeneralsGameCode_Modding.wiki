# Object Modules

# Weapon.ini

## Scatter Targer Improvements
Added new weapon parameters to tweak ScatterTargets

* `**ScatterTargetAligned = No**  ; (Aligns target pattern with the firing unit. Default = No)`

* `**ScatterTargetRandomOrder = Yes**  ; (Use target points random or linear order. Default = Yes)`

* `ScatterTargetRandomAngle = No; (Use a random angle for the target pattern. Default = No)`

* `**ScatterTargetMinScalar = 0**  ; (if > 0, the target scalar will be linearly scaled between min and max weapon range; ScatterTargetMinScalar defines the scalar at minimum range, while ScatterTargetScalar defines the value at maxium range.)`

These features can be used to e.g. fire a laser in a line, or create strafing runs for aircraft, by using a linear pattern with ScatterTargetAligned=Yes and ScatterTargetRandomOrder=No
