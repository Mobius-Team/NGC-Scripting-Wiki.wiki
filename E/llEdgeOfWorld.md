# [Function](functions): [[integer]] llEdgeOfWorld( [[vector]] pos, [[vector]] dir );
Checks if the border reached along the vector dir from the vector pos is the edge of the world (i.e., has no neighboring simulator). Returns TRUE if it hits the edge of the world, or FALSE if there is a neighboring simulator.

   * [[vector]] **pos** – Position vector in region coordinates.
   * [[vector]] **dir** – Direction vector.

The **z** component of **dir** is ignored.

## Caveats
* If the **x** and **y** components of **dir** are zero (like with [ZERO_VECTOR](https://wiki.secondlife.com/wiki/ZERO_VECTOR)), [TRUE](https://wiki.secondlife.com/wiki/TRUE) is always returned.
* **pos** must be in the region.
* Can only be used to detect directly adjacent regions, not diagonally adjacent regions
* This function will also return [TRUE](https://wiki.secondlife.com/wiki/TRUE) if [[llRequestSimulatorData]]() returns "up" for an adjacent region but that region doesn't visibly show when standing next to its border.

## Examples
### Example 1
```LSL
//--// Tells if there are neighboring sims on touch //--//

default{
  touch_start( integer vIntTouched ){
    vector vPosObject = llGetPos();
    if (!llEdgeOfWorld( vPosObject, <0.0, 1.0, 0.0> )){
      llOwnerSay( "There is a Sim to the North" );
    }
    if (!llEdgeOfWorld( vPosObject, <1.0, 0.0, 0.0> )){
      llOwnerSay( "There is a Sim to the East" );
    }
    if (!llEdgeOfWorld( vPosObject, <0.0, -1.0, 0.0> )){
      llOwnerSay( "There is a Sim to the South" );
    }
    if (!llEdgeOfWorld( vPosObject, <-1.0, 0.0, 0.0> )){
      llOwnerSay( "There is a Sim to the West" );
    }
  }
}
```

## See Also
### Functions
* [[llScriptDanger]]
### Constants
* [STATUS_DIE_AT_EDGE](https://wiki.secondlife.com/wiki/STATUS_DIE_AT_EDGE)
   * [STATUS_RETURN_AT_EDGE](https://wiki.secondlife.com/wiki/STATUS_RETURN_AT_EDGE)
