# [Function](functions): [[list]] llCastRay( [[vector]] start_pos, [[vector]] end_pos, [[list]] options );
Casts a ray into the physics world from start to end and reports collision data for intersections with objects based on options. Returns a list of strided values [UUID_1, {link_number_1}, hit_position_1, {hit_normal_1}, ..., status_code]. A negative status_code indicates an error; otherwise, it represents the number of hits.

   * [[vector]] **start_pos** – Starting location vector of the ray.
   * [[vector]] **end_pos** – Ending location vector of the ray.
   * [[list]] **options** – A list of option flags and their parameters to configure the raycast.

### **status_code**

**status_code** is a number tacked onto the end of the strided list to give you extra information about the ray cast.

If the cast succeeded, it will be \>=0 and will indicate the number of hits.

If the ray cast failed (which should only happen right now if the simulator performance is running low), you'll get a negative status code. [RCERR_SIM_PERF_LOW](https://wiki.secondlife.com/wiki/RCERR_SIM_PERF_LOW) will be used as the status code if the overall physics time in the simulator is too high to perform raycasts. The idea is that you will know to try your cast again in a few frames.

**status_code error codes and their meanings.**

| Status Code | V | Description |
| :--- | :--- | :--- |
| `RCERR_UNKNOWN` |   | The raycast failed for an unspecified reason. Please submit a bug report. |
| `RCERR_SIM_PERF_LOW` |   | The raycast failed because simulator performance is low. Wait a while and then try again. If possible reduce the scene complexity. |
| `RCERR_CAST_TIME_EXCEEDED` |   | The raycast failed because the parcel or agent has exceeded the maximum time allowed for raycasting. This resource pool is continually replenished, so waiting a few frames and retrying is likely to succeed. |

### [RCERR_CAST_TIME_EXCEEDED](https://wiki.secondlife.com/wiki/RCERR_CAST_TIME_EXCEEDED)

**Note:** [SCR-199](https://jira.secondlife.com/browse/SCR-199) indicates that pools have been removed from the main grid, so this return code should not appear.

**Tips for Efficient Raycasts:**
* Keep the max number of hits returned as small as possible
* Set as many [RC_REJECT_TYPES](https://wiki.secondlife.com/wiki/RC_REJECT_TYPES) as possible (of factors you can control, this will likely have the largest impact). For example, if you only want to know where the nearest agent is along a ray, use `[RC_REJECT_LAND](https://wiki.secondlife.com/wiki/RC_REJECT_LAND) | [RC_REJECT_PHYSICAL](https://wiki.secondlife.com/wiki/RC_REJECT_PHYSICAL) | [RC_REJECT_NONPHYSICAL](https://wiki.secondlife.com/wiki/RC_REJECT_NONPHYSICAL)`
* When possible, avoid raycasting through piles of prims and avoid raycasting against concave physics objects (anything with cut, hollow, twist, and so on, and any mesh object that has no decomposition and has physics type "prim"). Obviously this can't always be avoided, so some casts may take significantly longer than others. Plan for that with robust scripts that handle [RCERR_CAST_TIME_EXCEEDED](https://wiki.secondlife.com/wiki/RCERR_CAST_TIME_EXCEEDED) responsibly, namely by sleeping briefly after the call and waiting for a few frames to go by before trying again.

### **options** parameter

**options flags and their parameters**

| Flag | V | Parameters | Default Value | Description |
| :--- | :--- | :--- | :--- | :--- |
| [ `RC_REJECT_TYPES` ] |   | [ [[integer]] **filter** ] | [ 0 ] | Mask used to ignore specific types of objects (and avatars). |
| [ `RC_DATA_FLAGS` ] |   | [ [[integer]] **flags** ] | [ 0 ] | Described in the [RC_DATA_FLAGS](https://wiki.secondlife.com/wiki/#RC_DATA_FLAGS) section. |
| [ `RC_MAX_HITS` ] |   | [ [[integer]] **max_hits** ] | [ 1 ] | Maximum number of hits to return. Maximum value is 256. *To avoid performance issues, keep it small.* |
| [ `RC_DETECT_PHANTOM` ] |   | [ [[integer]] **detect_phantom** ] | [ [FALSE](https://wiki.secondlife.com/wiki/FALSE) ] | Set to [TRUE](https://wiki.secondlife.com/wiki/TRUE) (or nonzero) to detect phantom AND volume detect objects. It is not possible to detect only phantom objects or only volume detect objects. If set to [TRUE](https://wiki.secondlife.com/wiki/TRUE), phantom and volume detect objects will always be detected, even if [RC_REJECT_NONPHYSICAL](https://wiki.secondlife.com/wiki/RC_REJECT_NONPHYSICAL) and [RC_REJECT_PHYSICAL](https://wiki.secondlife.com/wiki/RC_REJECT_PHYSICAL) are set in [RC_REJECT_TYPES](https://wiki.secondlife.com/wiki/RC_REJECT_TYPES). |

### [RC_REJECT_TYPES](https://wiki.secondlife.com/wiki/RC_REJECT_TYPES)

**filter** is a bitwise-or combination of the following constants: [RC_REJECT_AGENTS](https://wiki.secondlife.com/wiki/RC_REJECT_AGENTS), [RC_REJECT_PHYSICAL](https://wiki.secondlife.com/wiki/RC_REJECT_PHYSICAL), [RC_REJECT_NONPHYSICAL](https://wiki.secondlife.com/wiki/RC_REJECT_NONPHYSICAL), and [RC_REJECT_LAND](https://wiki.secondlife.com/wiki/RC_REJECT_LAND).

**RC_REJECT_TYPES and their meanings.**

| Reject Type | V | Description |
| :--- | :--- | :--- |
| `RC_REJECT_AGENTS` |   | Avatars won't be detected. |
| `RC_REJECT_PHYSICAL` |   | [Physical](https://wiki.secondlife.com/wiki/Physical) objects won't be detected. |
| `RC_REJECT_NONPHYSICAL` |   | The opposite of the above flag. Objects without physics won't be detected. For phantom objects, see [RC_DETECT_PHANTOM](https://wiki.secondlife.com/wiki/RC_DETECT_PHANTOM). |
| `RC_REJECT_LAND` |   | Land won't be detected. This refers to actual [ground](https://wiki.secondlife.com/wiki/LlGround) only. |

If you reject everything, a script runtime error will be generated (as it makes no sense to do this). Using 0 as the filter value will accept all types (default).

Also note that seated agents are treated like unseated agents. As in, you either get seated and unseated agents in your results, or you use [RC_REJECT_AGENTS](https://wiki.secondlife.com/wiki/RC_REJECT_AGENTS) and get neither.

### [RC_DATA_FLAGS](https://wiki.secondlife.com/wiki/RC_DATA_FLAGS)

**flags** is a bitwise-or combination of: [RC_GET_NORMAL](https://wiki.secondlife.com/wiki/RC_GET_NORMAL), [RC_GET_ROOT_KEY](https://wiki.secondlife.com/wiki/RC_GET_ROOT_KEY), and [RC_GET_LINK_NUM](https://wiki.secondlife.com/wiki/RC_GET_LINK_NUM).

**RC_DATA_FLAGS and their meanings.**

| Data Flag | V | Description |
| :--- | :--- | :--- |
| `RC_GET_NORMAL` |   | Stride includes the [surface normal](https://wiki.secondlife.com/wiki/https://en.wikipedia.org/wiki/Normal_(geometry)) that was hit. |
| `RC_GET_ROOT_KEY` |   | The hit **uuid** will be replaced by the object's root instead of any child. |
| `RC_GET_LINK_NUM` |   | Stride includes the link number that was hit. |

Example return of successful raycast, using the default options:

```LSL
[key object_uuid, vector hit_position, integer status_code]
```

Example return of successful raycast, using [ [RC_DATA_FLAGS](https://wiki.secondlife.com/wiki/#RC_DATA_FLAGS), [RC_MAX_HITS](https://wiki.secondlife.com/wiki/#RC_DATA_FLAGS), 2 ] , with the raycast returning 2 collisions:

```LSL
[key object1_uuid, vector hit1_position, key object2_uuid, vector hit2_position, 2]
```

In the case of an error, or if the ray hits nothing, the resulting list only contains the status code:

```LSL
[integer status_code]
```

**Return values**

| Condition | Values returned |
| :--- | :--- |
| when **status_code** **< 0** | [ [[integer]] **status_code** ] |
| no [RC_DATA_FLAGS](https://wiki.secondlife.com/wiki/#RC_DATA_FLAGS) flags | **status_code** * [ [[key]] **object_uuid**, [[vector]] **hit_position** ] + [ [[integer]] **status_code** ] |
| [RC_GET_NORMAL](https://wiki.secondlife.com/wiki/#RC_DATA_FLAGS) | **status_code** * [ [[key]] **object_uuid**, [[vector]] **hit_position**, [[vector]] **surface_normal** ] + [ [[integer]] **status_code** ] |
| [RC_GET_LINKNUM](https://wiki.secondlife.com/wiki/#RC_DATA_FLAGS) | **status_code** * [ [[key]] **object_uuid**, [[integer]] **linknum**, [[vector]] **hit_position** ] + [ [[integer]] **status_code** ] |
| [RC_GET_NORMAL](https://wiki.secondlife.com/wiki/#RC_DATA_FLAGS)\|[RC_GET_LINKNUM](https://wiki.secondlife.com/wiki/#RC_DATA_FLAGS) | **status_code** * [ [[key]] **object_uuid**, [[integer]] **linknum**, [[vector]] **hit_position**, [[vector]] **surface_normal** ] + [ [[integer]] **status_code** ] |

## Caveats
* Depending upon the value of **flags** (provided via [RC_DATA_FLAGS](https://wiki.secondlife.com/wiki/#RC_DATA_FLAGS)), the number and types of values in the strides will vary. See [RC_DATA_FLAGS](https://wiki.secondlife.com/wiki/#RC_DATA_FLAGS) for details.
* [[llGetRot]] will not return an avatar's exact visual rotation because the viewer doesn't update the avatar's rotation under a threshold (see VWR-1331). To get an avatar's exact looking direction while in mouselook, use [[llGetCameraRot]] instead.
* [[llCastRay]] will not detect prims having no physics shape ([PRIM_PHYSICS_SHAPE_TYPE](https://wiki.secondlife.com/wiki/PRIM_PHYSICS_SHAPE_TYPE) = [PRIM_PHYSICS_SHAPE_NONE](https://wiki.secondlife.com/wiki/PRIM_PHYSICS_SHAPE_NONE)).
* [[llCastRay]] will not detect a prim if the line starts inside the prim. This makes it safe to use the prim position as the start location.
* [[llCastRay]] can detect the prim the script is in, if the start location is outside the prim.
* The result of this function has been noted to be **unreliable when the end point is out-of-bounds** (Occasionally returns status code 0 regardless of amount of objects hit). (See [this forum post](https://community.secondlife.com/forums/topic/486603-llcastray-returning-zero-hits-seemingly-at-random/))
   * The random failures seem to happen if the ray begins or ends more than 8 meters outside of current region bounds. Changes in only the ray's angle, or only in its position, may change the result. The result does not change if the exact same ray is cast again.

## Examples
### Example 1
This basic example will cast a ray from the center of the object, 10 meters forward, depending on the object's rotation.

```LSL
default
{
    touch_start(integer total_number)
    {
        vector start = llGetPos();
        vector end = start + <10,0,0> * llGetRot();

        list data = llCastRay(start, end, []);
        llOwnerSay(llList2CSV(data));
    }
}
```
### Example 2
This is an example attachment that casts a ray based on the owner's camera in mouselook. It has many applications for things like weapons, scripted interactions with the world (like allowing a HUD to display information about things the user is looking at), etc.

```LSL
integer gTargetChan = -9934917;

default
{
    attach(key id)
    {
        if (id != NULL_KEY)
        { 
            llRequestPermissions(id,PERMISSION_TAKE_CONTROLS|PERMISSION_TRACK_CAMERA);
        }
    }

    run_time_permissions (integer perm)
    {
        if (perm & PERMISSION_TAKE_CONTROLS|PERMISSION_TRACK_CAMERA) 
        {
            llTakeControls(CONTROL_LBUTTON|CONTROL_ML_LBUTTON,TRUE,FALSE);
        }
    }

    control (key id, integer level, integer edge)
    {
        // User must be in mouselook to aim the weapon
        if (level & edge & CONTROL_LBUTTON)
        {
            llSay(0,"You must be in Mouselook to shoot.  Type \"CTRL + M\" or type \"Esc\" and scroll your mouse wheel forward to enter Mouselook.");
        }
        // User IS in mouselook        
        if (level & edge & CONTROL_ML_LBUTTON)
        {
            vector start = llGetCameraPos();
            // Detect only a non-physical, non-phantom object. Report its root prim's UUID.
            list results = llCastRay(start, start+<60.0,0.0,0.0>*llGetCameraRot(),[RC_REJECT_TYPES,RC_REJECT_PHYSICAL|RC_REJECT_AGENTS|RC_REJECT_LAND,RC_DETECT_PHANTOM,FALSE,RC_DATA_FLAGS,RC_GET_ROOT_KEY,RC_MAX_HITS,1]);
            llTriggerSound(llGetInventoryName(INVENTORY_SOUND,0),1.0);
            llSleep(0.03);
            key target = llList2Key(results,0);
            // Tell target that it has been hit. 
            llRegionSayTo(target,gTargetChan,"HIT");
            // Target, scripted to listen on gTargetChan, can explode, change color, fall over .....
        }
    }            
}
```
### Example 3
This example handles the caveat about rays extending outside of region bounds by calculating the point where the ray intersects with the region's edge.

```LSL
vector GetRegionEdge(vector start, vector dir)
{
    float scaleGuess;
    float scaleFactor = 4095.99;
    if (dir.x)
    {
        scaleFactor = ((dir.x > 0) * 255.99 -start.x) / dir.x;
    }
    if (dir.y)
    {
        scaleGuess = ((dir.y > 0) * 255.99 - start.y) / dir.y;
        if (scaleGuess < scaleFactor) scaleFactor = scaleGuess;
    }
    if (dir.z)
    {
        scaleGuess = ((dir.z > 0) * 4095.99 - start.z) / dir.z;
        if (scaleGuess < scaleFactor) scaleFactor = scaleGuess;
    }
    return start + dir * scaleFactor;
}

default
{
    touch_start(integer total_number)
    {
        vector start = llGetPos();
        vector direction = <1,0,0> * llGetRot();
        vector end = GetRegionEdge(start, direction);

        list data = llCastRay(start, end, []);
        llOwnerSay(llList2CSV(data));
    }
}
```
### Example 4
This example casts a ray from the center of the object, 25 meters north, while applying different [RC_REJECT_TYPES](https://wiki.secondlife.com/wiki/RC_REJECT_TYPES) each time.

```LSL
integer filter;// default is 0

default
{
    state_entry()
    {
        string ownerName = llKey2Name(llGetOwner());
        llOwnerSay("Hello, " + ownerName + "!");
    }

    touch_start(integer total_number)
    {
        vector start = llGetPos();
        vector end = start - <0.0, -25.0, 0.0>;

        if ( filter > 8 )
            filter = 0;

        llOwnerSay("Filter " + (string)filter);

        list results = llCastRay(start, end, [RC_REJECT_TYPES, filter, RC_MAX_HITS, 4] );

        integer hitNum = 0;
        // Handle error conditions here by checking llList2Integer(results, -1) >= 0
        while (hitNum < llList2Integer(results, -1))
        {
            // Stride is 2 because we didn't request normals or link numbers
            key uuid = llList2Key(results, 2*hitNum);

            string name = "Land"; // if (uuid == NULL_KEY)

            if (uuid != NULL_KEY)
                name = llKey2Name(uuid);

            llOwnerSay("Hit " + name + ".");

            ++hitNum;
        }

        ++filter;
    }
}
```

## Notes
Use [[llDumpList2String]] to see what the output looks like when you try a new set of flags.

To quickly get the status code use `[[llList2Integer]](result, -1)`.

**Ideas for uses**:

* **Weapons** - Raycasts are the traditional tool used in game development for simulating projectile weapons. They are orders of magnitude more efficient than rezzing a prim and launching it from a weapon.
* **AI Objects** - Line-of-sight detection of avatars and other objects, or for navigating an environment by tracing rays about themselves. For example; casting rays directly downwards to determine the height and angle (normal) of the current floor surface, useful for non-physical object movement.
* **Intelligent Object Placement** - Static objects can be placed in-scene, but adjust themselves to their environment. For example; an object rezzed too high up may adjust its height to floor-level, or a computer console placed low down may cause an avatar to kneel to use it rather than standing.
* **Environment Analysis** - Can be used to determine the limitations of a surrounding area, such as determining if an object has been placed within a closed room. Not a test to be performed frequently due to quantity of rays required, but could be used by objects to switch off effects if unobserved (no-one within the room). Auto-adjusting furniture or objects to snap to walls, floors, and ceilings.

## See Also
### Functions
* [[llDetectedTouchNormal]]
