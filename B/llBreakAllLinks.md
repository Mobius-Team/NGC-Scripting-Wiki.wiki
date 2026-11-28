# [Function](functions): llBreakAllLinks();
Delinks all prims in the linkset. Requires the PERMISSION_CHANGE_LINKS runtime permission, which must be requested and granted by the owner.

## Caveats
   * Requires the `PERMISSION_CHANGE_LINKS` permission.
* This function fails if the owner does not have edit permissions on the object containing the script, the system message "*Delink failed because you do not have edit permission*" is received by the owner.

## Examples
### Example 1
```LSL
//-- requests permission to change linkes, then breaks all links on touch.
default{
  state_entry(){
    llRequestPermissions( llGetOwner(), PERMISSION_CHANGE_LINKS );
  }

  run_time_permissions( integer vBitPermissions ){
    if (PERMISSION_CHANGE_LINKS & vBitPermissions){
      state sMain;
    }else{
      llResetScript();
    }
  }
}

state sMain{
  touch_start( integer vIntTouched ){
    llBreakAllLinks();
  }
}
```

## See Also
### Functions
* [[llBreakLink]] – Break a link
   * [[llCreateLink]] – Link to another object
### Events
* [changed](https://wiki.secondlife.com/wiki/changed) – [CHANGED_LINK](https://wiki.secondlife.com/wiki/CHANGED_LINK)
