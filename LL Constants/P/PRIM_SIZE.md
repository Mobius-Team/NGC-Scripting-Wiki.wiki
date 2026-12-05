# [Constant](constants): [[integer]] PRIM_SIZE = 7;
Prim parameter [PRIM_SIZE, vector size] to get or set the prim's physical dimensions (equivalent to [[llGetScale]]/llSetScale).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `7` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Caveats
* Does not work on [[physical|STATUS_PHYSICS]] prims.

## Examples
### Example 1
```LSL
//Changing the prim size and rotation
default
{
  touch_start(integer total_number)
  {
    llSetPrimitiveParams([
        PRIM_SIZE, <0.25,0.5,1.0>,
        PRIM_ROTATION, <1.0, 0.0, 0.0, 0.0>
      ]);
  }
}
```

## See Also
### Functions
* [[llGetPrimitiveParams]]
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetScale]]
* [[llSetScale]]
