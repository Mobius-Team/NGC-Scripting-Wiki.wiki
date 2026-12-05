# [Constant](constants): [[integer]] PRIM_ROT_LOCAL = 29;
Prim parameter [PRIM_ROT_LOCAL, rotation local_rot] to get or set the local rotation of a prim (equivalent to [[llGetLocalRot]]/llSetLocalRot).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `29` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Examples
### Example 1
```LSL
integer isRotated = FALSE;
vector rotated = <25, 25, 0>;
rotation notRotated = ZERO_ROTATION;
rotation rot;

default
{
    state_entry()
    {
        rotated *= DEG_TO_RAD;
        rot = llEuler2Rot( rotated );
    }
    
    touch_start(integer total_number)
    {
        if( isRotated ) 
        {
            llSetLinkPrimitiveParams( 2, [PRIM_ROT_LOCAL, notRotated] );
            isRotated = FALSE;
        }
        
        else if( !isRotated ) 
        {
            isRotated = TRUE;
            llSetLinkPrimitiveParams( 2, [PRIM_ROT_LOCAL, rot] );
        }
    }
}
```

## See Also
### Functions
* [llGetPrimitiveParams/ja](https://wiki.secondlife.com/wiki/llGetPrimitiveParams/ja)
* [llGetLinkPrimitiveParams/ja](https://wiki.secondlife.com/wiki/llGetLinkPrimitiveParams/ja)
* [llSetPrimitiveParams/ja](https://wiki.secondlife.com/wiki/llSetPrimitiveParams/ja)
* [llSetLinkPrimitiveParams/ja](https://wiki.secondlife.com/wiki/llSetLinkPrimitiveParams/ja)
* [llGetRot/ja](https://wiki.secondlife.com/wiki/llGetRot/ja)
* [llSetRot/ja](https://wiki.secondlife.com/wiki/llSetRot/ja)
* [llSetLocalRot/ja](https://wiki.secondlife.com/wiki/llSetLocalRot/ja)
* [llGetLocalRot/ja](https://wiki.secondlife.com/wiki/llGetLocalRot/ja)
* [llGetRootRotation/ja](https://wiki.secondlife.com/wiki/llGetRootRotation/ja)
* [llGetObjectDetails/ja](https://wiki.secondlife.com/wiki/llGetObjectDetails/ja)
### Events
* [changed/ja](https://wiki.secondlife.com/wiki/changed/ja) – -->
### Constants
<!---->
