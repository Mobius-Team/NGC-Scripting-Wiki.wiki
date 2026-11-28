# [Function](functions): [[float]] llGetCameraFOV();
Returns a float representing the camera's current field of view (FOV) in radians of the agent who granted PERMISSION_TRACK_CAMERA. Returns 0.0 if permissions are not granted.

## Caveats
   * Requires the `PERMISSION_TRACK_CAMERA` permission.
Returns zero when permissions have not been granted.

## Examples
### Example 1
```LSL
// say the camera aspect ratio and field of view (FOV)
integer has_perms = FALSE;
default
{
    on_rez(integer a)
    {
        llResetScript();
        has_perms = FALSE;
    }
    state_entry()
    {
        llRequestPermissions(llGetOwner(), PERMISSION_TRACK_CAMERA);
    }
    run_time_permissions(integer permission)
    {
        has_perms = (permission == PERMISSION_TRACK_CAMERA);
    }
    touch_start(integer num_touches)
    {
        if (has_perms)
        {
            float aspect = llGetCameraAspect();
            float fov = llGetCameraFOV();
            llOwnerSay("aspect = " + (string)aspect + "  FOV = " + (string)fov);
        }
        else
        {
            llRequestPermissions(llGetOwner(), PERMISSION_TRACK_CAMERA);
        }
    }
}
```

## See Also
### Functions
* llGetCameraAspect
   * llGetCameraPos
   * llGetCameraRot
   * llSetCameraParams
   * llSetCameraAtOffset
   * llSetCameraEyeOffset
