# [Function](functions): llVolumeDetect( [[integer]] detect );
If detect is TRUE, enables VolumeDetect (object becomes phantom and physical objects/avatars can pass through it). Triggers collision_start on initial intersection and collision_end when intersection stops (standard collision events are suppressed while intersecting).

   * [[integer]] **detect** – Boolean. If TRUE, enables VolumeDetect; if FALSE (default), disables it.

* | Events
   * Supported
   * | [collision_start](https://wiki.secondlife.com/wiki/collision_start)
      * [collision_end](https://wiki.secondlife.com/wiki/collision_end)
   * | [land_collision_start](https://wiki.secondlife.com/wiki/land_collision_start)
      * [land_collision](https://wiki.secondlife.com/wiki/land_collision)
      * [land_collision_end](https://wiki.secondlife.com/wiki/land_collision_end)

### Differences

There are a couple differences in how Phantom and VolumeDetect handle collisions; specifically which events are supported and how they handle the ground.

### VolumeDetect

* When physical they fall through the ground with the risk of going off-world.
* [collision](https://wiki.secondlife.com/wiki/collision) events are not triggered

### Phantom

* When physical they collide with the ground but will not pass through (normal physical object behavior), land collision events are queued.

This works much like Phantom, but unlike Phantom, VolumeDetect objects trigger [collision_start](https://wiki.secondlife.com/wiki/collision_start) and [collision_end](https://wiki.secondlife.com/wiki/collision_end) events when interpenetrating. Collision events will trigger in any script in the object.

## Caveats
* It can only be applied to the root prim (which will make the entire object VolumeDetect).
* If the volume detecting object is *not* physical, it can only detect physical objects and avatars. If the object *is* physical, it can detect its collisions with static and [[keyframed motion|llSetKeyframedMotion]] objects as well.

### Attachments

**Note:** Attachments are not included in the avatar's bounding box. Collision events received by attachments are collisions the avatar is having with the world, not collisions the attachment is having. Nothing actually can collide with an attachment. 
* It is meaningless to enabled on attachments. Attachments cannot collide with anything.
* Attachments do not receive collision events for avatar collisions with VolumeDetect objects.
   * Attachments do receive collision events for avatar collisions with non-VolumeDetect, non-phantom objects.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llVolumeDetect(TRUE); // Starts llVolumeDetect
    }
    collision_start(integer total_number)
    {
        llSay(0, "Detected!"); // Tells you when something penetrates the prim
    }
}
```

## See Also
### Functions
* [[llPassCollisions]]
### Events
* [collision_start](https://wiki.secondlife.com/wiki/collision_start)
   * [collision](https://wiki.secondlife.com/wiki/collision)
   * [collision_end](https://wiki.secondlife.com/wiki/collision_end)
