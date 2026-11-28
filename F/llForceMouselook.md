# [Function](functions): llForceMouselook( [[integer]] mouselook );
Sets whether any avatar sitting on this prim is forced into mouselook mode. Setting mouselook to TRUE forces the mode; FALSE (default) allows the avatar to keep their current camera mode.

   * [[integer]] **mouselook** – Boolean. If TRUE, forces a sitting avatar into mouselook; if FALSE, allows them to keep their current camera mode.

A [[sit target|llSitTarget]] is not necessary for this function to work.

## Caveats
* This function has no effect on avatars already seated.
* The user may exit mouselook mode at any time.
   * This can be detected by polling [[llGetAgentInfo]].
* There is nothing stopping someone from modifying or making a client that ignores this.

## Examples
### Example 1
**Force Mouselook on Sit**

```LSL
default
{
    state_entry()
    {
        llForceMouselook(TRUE); // Forces sitting avatars into mouselook.

        llForceMouselook(FALSE); // Reverts the setting to the default...
                                 // ...as with a newly created prim.
    }
}
```

## See Also
### Functions
* [[llAvatarOnSitTarget]]
   * [[llGetAgentInfo]]
   * [[llGetCameraRot]]
   * [[llSetCameraAtOffset]]
   * [[llSetCameraEyeOffset]]
