# [Constant](constants): [[integer]] PRIM_ROTATION = 8;
Prim parameter [PRIM_ROTATION, rotation global_rot] to get or set the global rotation of the prim (equivalent to [[llGetRot]]/llSetRot; note that setting this on child prims may be broken).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `8` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        /* This is rotates only once and just gradually that once */
        vector rotationAngle = <2.3, 5.5, 9.7>; 
        rotation rot = llEuler2Rot( rotationAngle );
        llSetLinkPrimitiveParams(2, [ PRIM_ROTATION, rot ]);
    }
}
```

## See Also
### Functions
* [[llGetPrimitiveParams]]
* [[llGetLinkPrimitiveParams]]
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetRot]]
* [[llSetRot]]
* [[llSetLocalRot]]
* [[llGetLocalRot]]
* [[llGetRootRotation]]
* [[llGetObjectDetails]]
### Events
* [[changed]] – -->
### Constants
<!---->
