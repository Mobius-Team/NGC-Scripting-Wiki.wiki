# [Function](functions): [[vector]] llGetRootPosition();
Returns a vector representing the position (in region coordinates) of the root prim of the linkset containing the script.

## Examples
### Example 1
```LSL
default{
  touch_start( integer vIntTouched ){
    string vStrMessage = "The prim with this script is ";
    if (llGetPos() != llGetRootPosition()){
      vStrMessage += "NOT ";
    }
    llSay( PUBLIC_CHANNEL, vStrMessage + "centered on the root prim." );
  }
}
```

## Notes
```LSL
//-- there is no llSetLocalPos, this adds the functionality
//-- to match llGetLocalPos() in a child prim
fSetLocalPos( vector vPosOffset ){
  llSetPos( llGetRootPosition() + vPosOffset );
}
//-- this will move a root prim by the offset, or set the
//-- position of a child prim relative to the root.
```

## See Also
### Functions
* [[llGetLocalPos]] – Gets the child prims position relative to the root
   * [[llGetPos]] – Gets the prims global position
   * [[llSetPos]] – Sets the prims global position
