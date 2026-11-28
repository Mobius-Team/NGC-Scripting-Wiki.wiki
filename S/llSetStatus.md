# [Function](functions): llSetStatus( [[integer]] status, [[integer]] value );
Sets the object status attributes specified by status to value.

   * [[integer]] **status** – Bitmask representing the STATUS_* flag(s) to change.
   * [[integer]] **value** – Boolean. If TRUE, enables the status; if FALSE, disables it.

## Caveats
* Status is an object attribute; all prims in an object share the same status.
   * Except for [STATUS_BLOCK_GRAB](https://wiki.secondlife.com/wiki/STATUS_BLOCK_GRAB), this only affects the prim the script is in, child prims in linked objects will not be affected.
      * Use [STATUS_BLOCK_GRAB_OBJECT](https://wiki.secondlife.com/wiki/STATUS_BLOCK_GRAB_OBJECT) to block grabbing of a link_set.
* Setting [STATUS_PHYSICS](https://wiki.secondlife.com/wiki/STATUS_PHYSICS) fails silently in attached objects. ~ [#SVC-6549](https://wiki.secondlife.com/wiki/#SVC-6549)
* The [STATUS_ROTATE_X](https://wiki.secondlife.com/wiki/STATUS_ROTATE_X), [STATUS_ROTATE_Y](https://wiki.secondlife.com/wiki/STATUS_ROTATE_Y) and [STATUS_ROTATE_Z](https://wiki.secondlife.com/wiki/STATUS_ROTATE_Z) flags all require that the object first be made physical to have any effect.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llSetStatus( STATUS_DIE_AT_EDGE | STATUS_PHYSICS, TRUE);
        llSetStatus( STATUS_ROTATE_X | STATUS_ROTATE_Y, FALSE);
    }
}
```

## See Also
### Functions
* [[llGetStatus]] – Gets the object status.
