# [Function](functions): llRezObject( [[string]] item, [[vector]] pos, [[vector]] vel, [[rotation]] rot, [[integer]] start_param );
Instantiates the named inventory object with the bounding box centered at pos with velocity vel and rotation rot, passing param as the on_rez start parameter. The vel parameter is ignored if the rezzed object is non-physical.

   * [[string]] **item** – Name of the object in the prim's inventory to rez.
   * [[vector]] **pos** – Position vector in region coordinates where the center of the object will be placed.
   * [[vector]] **vel** – Initial velocity vector (maximum magnitude ~200m/s).
   * [[rotation]] **rot** – Initial rotation of the rezzed object.
   * [[integer]] **start_param** – Start parameter passed to the rezzed object's on_rez event (accessible via [[llGetStartParameter]]).

The root of **inventory** is not at **pos** but the [[center|llGetGeometricCenter]] of **inventory** is.

To have the root prim at **pos** use [[llRezAtRoot]] instead.

## Caveats
   * This function causes the script to sleep for 0.1 seconds.
* Silently fails to rez **inventory** (to have it's geometric center at **pos**) if **pos** is too far from the geometric center of the object trying to rez **inventory**.
   * If your script is mysteriously failing to rez things, make sure you haven't (say) written "`<0.0,0.0,1.0>`" for the **pos** parameter rather than (say) `[[llGetPos]]() + <0.0,0.0,1.0>`".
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
```LSL
default
{
     touch_start(integer param)
     {
          llRezObject("Object", llGetPos() + <0.0,0.0,1.0>, <0.0,0.0,0.0>, <0.0,0.0,0.0,1.0>, 0);
     }
}
```
### Example 2
```LSL
// Rez an object on touch, with relative position, rotation, and velocity all described in the rezzing prim's coordinate system.
string object = "Object"; // Name of object in inventory
vector relativePosOffset = <2.0, 0.0, 1.0>; // "Forward" and a little "above" this prim
vector relativeVel = <1.0, 0.0, 0.0>; // Traveling in this prim's "forward" direction at 1m/s
rotation relativeRot = <0.707107, 0.0, 0.0, 0.707107>; // Rotated 90 degrees on the x-axis compared to this prim
integer startParam = 10;

default
{
    touch_start(integer a)
    {
        vector myPos = llGetPos();
        rotation myRot = llGetRot();

        vector rezPos = myPos+relativePosOffset*myRot;
        vector rezVel = relativeVel*myRot;
        rotation rezRot = relativeRot*myRot;

        llRezObject(object, rezPos, rezVel, rezRot, startParam);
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
* [[llRezObjectWithParams]] – Modern alternative with more parameters.
   * [[llRezAtRoot]] – Rezzes the object at the requested position
   * [[llGetStartParameter]]
   * [[llGodLikeRezObject]]
   * [[llGetParcelFlags]] – Test if the parcel allows this script to rez
### Events
* [object_rez](https://wiki.secondlife.com/wiki/object_rez) – triggered when this object rezzes an object from inventory
### Constants
* [PRIM_TEMP_ON_REZ](https://wiki.secondlife.com/wiki/PRIM_TEMP_ON_REZ)
