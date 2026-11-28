# [Function](functions): llResetAnimationOverride( [[string]] anim_state );
Resets the animation override for anim_state to its default value (use 'ALL' to reset all states). Requires the PERMISSION_OVERRIDE_ANIMATIONS permission.

   * [[string]] **anim_state** – Animation state string (or 'ALL') to reset.

If **anim_state** equals "ALL", all animation states are reset.

## Caveats
   * Requires the `PERMISSION_OVERRIDE_ANIMATIONS` permission.

## See Also
### Functions
* [[llGetAnimationOverride]]
   * [[llResetAnimationOverride]]
### Articles
* [Internal_Animations](https://wiki.secondlife.com/wiki/Internal_Animations) – lists internal Animations always available
