# [Function](functions): llDamage( [[key]] target, [[float]] damage, [[integer]] damage_type );
Generates a damage event delivering the specified amount of damage and damage_type to the targeted avatar or task in the same region.

   * [[key]] **target** – Key of the target avatar or task to receive damage.
   * [[float]] **damage** – Amount of damage to inflict (can exceed 100, unlike collision-based damage).
   * [[integer]] **damage_type** – Type of damage to deliver to the target (can correspond to a DAMAGE_TYPE_* constant).

The llDamage function triggers a damage event on the targeted task. If any scripts in the target process the [on_damage](https://wiki.secondlife.com/wiki/on_damage) event, they will be fired before the damage is applied or distributed.

## Caveats
* Calls are throttled to a rate of ≤10/30sec per recipient. Exceptions are:
   * Recipient is avatar of the attachment.
   * Recipient is sitting on the object.
* Triggering the damage throttle will shout an error to the debug channel and the script will continue running. 
* The prim containing the script and the prim receiving the damage must both be in damage enable parcels. 
* Targeting a seated avatar will redirect damage to the object the avatar is sitting on.

The [on_damage](https://wiki.secondlife.com/wiki/on_damage) event will NOT be triggered if the source of the damage is either:
* An attachment on the avatar.
* An object or vehicle that the avatar is sitting on.

[final_damage](https://wiki.secondlife.com/wiki/final_damage) will be triggered as normal.

The damage throttle is skipped if:
* Damage is negative.
* The source is an attachment on the avatar.
* The source is an object that the avatar is sitting on.
* The source is an object owned by a parcel owner or land group.

## See Also
### Functions
* [[llDetectedDamage]]
   * [[llAdjustDamage]]
### Events
* [on_damage](https://wiki.secondlife.com/wiki/on_damage)
   * [final_damage](https://wiki.secondlife.com/wiki/final_damage)
