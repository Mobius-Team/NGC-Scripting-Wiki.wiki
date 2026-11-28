# [Function](functions): [[key]] llRezObjectWithParams( [[string]] item, [[list]] options );
Instantiates the named inventory object (defaulting to the rezzing prim's position unless REZ_POS is specified) using the initial set of parameters specified in options. Returns the key of the rezzed object, or a blank key on failure.

   * [[string]] **item** – Name of the object in the prim's inventory to rez.
   * [[list]] **options** – A list of REZ_* options to configure the rezzed object's attributes.

## Caveats
   * This function causes the script to sleep for 0.1 seconds.
* Silently fails to rez **inventory** if REZ_POS is too far from the geometric center of the object trying to rez **inventory** (generally 10 meters; see [[llRezObject]]).
* When scripting attachments meant to rez objects, remember that when used in the root of an ([attached](https://wiki.secondlife.com/wiki/attach)) [attachment](https://wiki.secondlife.com/wiki/attachment) `[[llGetPos]]` doesn't return the position of the attachment but instead returns the position of the avatar's bounding box geometric center. Read [[llGetPos]] and [[llParticleSystem Caveats|llParticleSystem]] for more information.
* If the object is unattached and the owner of the object does not have copy permission  on **inventory**, the object will no longer be present in inventory after it is rezzed (so another attempt to rez (the same object) will fail); if the owner does have copy permission, then a copy is rezzed, and the original **inventory** remains in inventory.
* If the object is attached and the owner of the object does not have copy permission  on **inventory**, an error is shouted on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL): "Cannot rez no copy objects from an attached object."
* Silently fails if you don't have offline building rights on the land. To have the right, your objects needs to *either*: 
   * Be on land you own yourself.
   * Be on land where anyone is allowed to build, e.g. a sandbox. 
   * Be deeded to the group that owns the land.
   * Be set to the same group that owns the land and the land have the parcel flag 'allow group to build' set.
   * The group role "Always allow 'Create Objects'" will only work to override this when you are online, in the region, or have a child agent in the region. See [SVC-3145](https://wiki.secondlife.com/wiki/#SVC-3145) in the Issues subsection of Deep Notes for more information.
* See [object_rez](https://wiki.secondlife.com/wiki/object_rez) for examples on how to establish communications between the rezzing object and the new prim.

## Examples
### Example 1
The list of parameters is entirely optional. If you want to rez an object exactly where the rezzer is, you may call the function with an empty list.

```LSL
default
{
    touch_start(integer total_number)
    {
        llRezObjectWithParams("Object", []);
    }
}
```
### Example 2
The below example rezzes an object slightly above the rezzer, slowly spinning and with automatic cleanup. See [Temporary](https://wiki.secondlife.com/wiki/Category:LSL_Temporary)

```LSL
default
{
    touch_start(integer total_number)
    {
        llRezObjectWithParams("Object", [
            REZ_FLAGS, REZ_FLAG_TEMP | REZ_FLAG_PHANTOM,
            REZ_POS, <0,0,1>, TRUE, TRUE,
            REZ_OMEGA, <0,0,1>, TRUE, 0.5, PI
        ]);
    }
}
```
### Example 3
The below is a basic example of firing a typical bullet from a worn attachment. The bullet is fired with a left-click during [mouselook](https://wiki.secondlife.com/wiki/mouselook).

```LSL
default
{
    control(key id, integer level, integer edge)
    {
        integer click = level & edge;

        if (click & CONTROL_ML_LBUTTON) {
            llRezObjectWithParams("Bullet", [
                REZ_POS, <2,0,0>, TRUE, TRUE, // Relative offset 2 meters forward
                REZ_ROT, ZERO_ROTATION, TRUE, // Relative rotation
                REZ_VEL, <100,0,0>, TRUE, FALSE, // Relative velocity 100m/s forward
                REZ_DAMAGE, 40,
                REZ_LOCK_AXES, <1,1,1>, // Disable all rotation
                REZ_FLAGS, 0
                | REZ_FLAG_PHYSICAL
                | REZ_FLAG_TEMP
                | REZ_FLAG_DIE_ON_COLLIDE
                | REZ_FLAG_DIE_ON_NOENTRY
                | REZ_FLAG_NO_COLLIDE_OWNER
                | REZ_FLAG_NO_COLLIDE_FAMILY
                | REZ_FLAG_BLOCK_GRAB_OBJECT
            ]);
        }
    }

    run_time_permissions(integer perm)
    {
        if (perm) {
            llTakeControls(CONTROL_ML_LBUTTON, TRUE, FALSE);
        }
    }

    attach(key id)
    {
        if (id) {
            llRequestPermissions(llGetOwner(), PERMISSION_TAKE_CONTROLS);
        }
    }

    state_entry()
    {
        if (llGetAttached()) {
            llRequestPermissions(llGetOwner(), PERMISSION_TAKE_CONTROLS);
        }
    }
}
```

## Notes
**Maximum rez distance**
* The **distance** scales with the size of the object the script is in.
   * The formula is `10 + llVecMag(llGetScale()) * 0.5`
* The **distance** measured is between the [[center|llGetPos]] of the rezzing **prim** and the [[center|llGetPos]] of the **prim** that is rezzed.
   * The tests did not include rezzing from or the rezzing of link_set objects.
   * A `0.01` meter cube could rez just beyond `10.0` meters away.
   * A `10.0` meter cube could rez just beyond `18.66` meters away.
   * A `32.0` meter cube could rez just beyond `37.71` meters away.
   * A `64.0` meter cube could rez just beyond `65.42` meters away.

## See Also
### Functions
* [[llRezAtRoot]] – Rezzes the object at the requested position
   * [[llRezObject]] – Rezzes the object at the requested position
   * [[llGetStartString]]
   * [[llGetStartParameter]]
   * [[llGodLikeRezObject]]
   * [[llGetParcelFlags]] – Test if the parcel allows this script to rez
### Events
* [object_rez](https://wiki.secondlife.com/wiki/object_rez) – triggered when this object rezzes an object from inventory
### Constants
* [PRIM_TEMP_ON_REZ](https://wiki.secondlife.com/wiki/PRIM_TEMP_ON_REZ)
