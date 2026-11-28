# [Function](functions): llSetPhysicsMaterial( [[integer]] mask, [[float]] gravity_multiplier, [[float]] restitution, [[float]] friction, [[float]] density );
Configures the physical characteristics of an object. The mask bitfield specifies which of the other parameters (gravity_multiplier, restitution, friction, or density) should be applied to the object.

   * [[integer]] **mask** – Bitwise mask combination specifying which of the floats (DENSITY, FRICTION, RESTITUTION, or GRAVITY_MULTIPLIER) to apply.
   * [[float]] **gravity_multiplier** – Gravity multiplier float value (range [-1.0, +28.0], default is 1.0).
   * [[float]] **restitution** – Elasticity restitution float value (range [0.0, 1.0]).
   * [[float]] **friction** – Friction coefficient float value (range [0.0, 255.0]).
   * [[float]] **density** – Density float value in kg/m³ (range [1.0, 22587.0]).

## Caveats
* Using [PRIM_MATERIAL](https://wiki.secondlife.com/wiki/PRIM_MATERIAL) to set the material type will reset the values for **friction** and **restitution** to that material's defaults.
* [[llSetPhysicsMaterial]] silently fails if called from an attachment.

## Examples
### Example 1
* Basic Example

```LSL
     llSetPhysicsMaterial(FRICTION, 1.0,0.9,0.1,0.5); // Sets FRICTION to 0.1
```
### Example 2
* Multiple Settings

```LSL
     llSetPhysicsMaterial(GRAVITY_MULTIPLIER | RESTITUTION | FRICTION | DENSITY, 0.5,0.9,0.1,1.0);
```

## See Also
### Functions
* [[llGetPhysicsMaterial]]
   * [[llSetBuoyancy]] – Set how gravity interacts with an object. Works in attachments (changes are applied to the avatar).
### Constants
* [PRIM_MATERIAL](https://wiki.secondlife.com/wiki/PRIM_MATERIAL)
