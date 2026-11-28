# [Function](functions): llModifyLand( [[integer]] action, [[integer]] brush );
Modifies the terrain using the specified land action and brush size (0, 1, or 2, corresponding to 2m x 2m, 4m x 4m, or 8m x 8m).

   * [[integer]] **action** – LAND_* action flag to perform (e.g., LAND_LEVEL, LAND_RAISE, LAND_LOWER, LAND_SMOOTH, LAND_NOISE, or LAND_REVERT).
   * [[integer]] **brush** – Brush size (0, 1, or 2, representing 2m x 2m, 4m x 4m, or 8m x 8m).

The position of the prim is used to determine the input for various flags.

| Action |   | Description |
| :--- | :--- | :--- |
| `LAND_LEVEL` |   |   |
| `LAND_RAISE` |   |   |
| `LAND_LOWER` |   |   |
| `LAND_SMOOTH` |   |   |
| `LAND_NOISE` |   |   |
| `LAND_REVERT` |   |   |

* `LAND_BRUSH_SMALL`
   * 0
   * *Size:* 2m x 2m
* `LAND_BRUSH_MEDIUM`
   * 1
   * *Size:* 4m x 4m
* `LAND_BRUSH_LARGE`
   * 2
   * *Size:* 8m x 8m
* ~~`LAND_SMALL_BRUSH`~~
   * 1
   * *Size:* 4m x 4m
* ~~`LAND_MEDIUM_BRUSH`~~
   * 2
   * *Size:* 8m x 8m
* ~~`LAND_LARGE_BRUSH`~~
   * 3
   * *Size:* 8m x 8m
* The "LAND_*_BRUSH constants are wrong.
   * Use the "LAND_BRUSH_*" constants instead.

## Caveats
* This function has no effect if the script's owner is offline or not in the same sim as the scripted object.
* Uncontrolled use of llModifyLand in scripted objects may force the region's navmesh to rebake continually and cause Memory Allocated for the region to exceed its limit, making it impossible to rez objects. (BUG-9047)
* This function has no effect if the scripted object is deeded to a group.
* "LAND_BRUSH_*" constants are only present on Lua-enabled sims. On older sims, use their values 0, 1, and 2 instead. The "LAND_*_BRUSH" constants have incorrect values and are not recommended
* If the script is in a prim that is attached to an avatar or is in the child prim of a linkset, then the local position relative to it's attachment point or root prim is used rather than the position within the region. (BUG-4929)
* If land is not owned by script owner or the owner doesn't have terraform permissions, the script will silently fail.
* You cannot change altitude beyond land terraform limits for the specified parcel..

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llSetTimerEvent(0.1);
    }
    
    timer()
    {
        llModifyLand(LAND_LEVEL, LAND_BRUSH_SMALL);
    }
}
```
