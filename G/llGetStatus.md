# [Function](functions): [[integer]] llGetStatus( [[integer]] status );
Returns a boolean integer indicating whether the specified status flag status is enabled for the object.

   * [[integer]] **status** – Single STATUS_* flag to check.

## Caveats
* Status is an object attribute; all prims in an object share the same status.
   * [STATUS_BLOCK_GRAB](https://wiki.secondlife.com/wiki/STATUS_BLOCK_GRAB) only really deals with the root prim. Try [STATUS_BLOCK_GRAB_OBJECT](https://wiki.secondlife.com/wiki/STATUS_BLOCK_GRAB_OBJECT) instead.
* Querying for [STATUS_CAST_SHADOWS](https://wiki.secondlife.com/wiki/STATUS_CAST_SHADOWS) always returns [FALSE](https://wiki.secondlife.com/wiki/FALSE) regardless of the setting.
* Only one flag should be specified at a time. As of Second Life Server 2022-09-09.574921, if more than one flag is specified, STATUS_DIE_AT_NO_ENTRY takes priority, followed by STATUS_BLOCK_GRAB_OBJECT, STATUS_DIE_AT_EDGE, STATUS_RETURN_AT_EDGE, STATUS_BLOCK_GRAB, STATUS_SANDBOX, STATUS_ROTATE_Z, STATUS_ROTATE_Y, STATUS_ROTATE_X, STATUS_PHANTOM, and STATUS_PHYSICS.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        if (llGetStatus(STATUS_PHYSICS))
        {
            llSay(0, "This object is physical");
        }
        else
        {
            llSay(0, "This object is not physical");
        }
    }
}
```

## See Also
### Functions
* [[llSetStatus]] – Sets the object status.
