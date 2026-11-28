# [Function](functions): llCollisionFilter( [[string]] name, [[key]] id, [[integer]] accept );
Sets the collision filter, either exclusively or inclusively. If accept is TRUE, only collisions matching name and id are processed; if FALSE, matches are excluded. Pass an empty string or NULL_KEY to name or id to skip filtering on that parameter.

   * [[string]] **name** – Specific object name or avatar legacy name to filter for.
   * [[key]] **id** – Group, avatar, or object UUID to filter by.
   * [[integer]] **accept** – Boolean. If TRUE, only collisions matching the name and id filters are processed; if FALSE, matching collisions are excluded.

If **accept** == [TRUE](https://wiki.secondlife.com/wiki/TRUE), only accept collisions with objects **name** AND **id** (either is optional), otherwise with objects not **name** AND **id**

If **name** or **id** are blank they are not used to filter incoming messages (or you could say they match everything).
If **id** is an invalid key or a [null key](https://wiki.secondlife.com/wiki/NULL_KEY), it is considered blank.

## Caveats
* Any call of llCollisionFilter in the same event as [[llVolumeDetect]] changing (not just being called, but actually moving from [FALSE](https://wiki.secondlife.com/wiki/FALSE) to [TRUE](https://wiki.secondlife.com/wiki/TRUE) or vice versa) will be disregarded (before or after), **if** the event handler previously called a user-defined function. See [#SVC-2490](https://wiki.secondlife.com/wiki/#SVC-2490)
   * You can get around this by calling them in separate events, such as [touch_start](https://wiki.secondlife.com/wiki/touch_start) and [touch_end](https://wiki.secondlife.com/wiki/touch_end).
* Damage caused by [[llSetDamage]] will still apply to a filtered avatar.
   * Consequently, the object will immediately die on collision with the avatar. (And kill the avatar their health reaches 0.)

## Examples
### Example 1
* Stop filtering:

```LSL
llCollisionFilter("", NULL_KEY, TRUE);
```
### Example 2
* Filter out all collisions:

```LSL
llCollisionFilter("", NULL_KEY, FALSE);
```
### Example 3
This script, placed in a wearable object, detects a collision when the person wearing it collides with an object named "Post":
* 1st instance :

an object named "Post" has several child prims named "Object" .
The prim named "Post" hits the scripted object or scripted prim , the collision will be detected
* 2nd instance :

an object named "Post" has several child prims named "Object" .
A child prim named "Object" hits the scripted object or scripted prim, the collision will be detected
* 3rd instance :

an object named "Object" has several child prims named "Post" .
A prim named "Post" hits the scripted object or scripted prim, the collision will not be detected

```LSL
default
{
    state_entry()
    {
        llCollisionFilter("Post","",TRUE);
    }

    collision_start(integer total_number)
    {
        llSay(0, "OUCH!");
    }
}
```

## See Also
### Functions
* [[llPassCollisions]]
   * [[llVolumeDetect]]
### Events
* [collision_start](https://wiki.secondlife.com/wiki/collision_start)
   * [collision](https://wiki.secondlife.com/wiki/collision)
   * [collision_end](https://wiki.secondlife.com/wiki/collision_end)
