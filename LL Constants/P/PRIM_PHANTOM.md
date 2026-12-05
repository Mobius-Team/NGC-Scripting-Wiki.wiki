# [Constant](constants): [[integer]] PRIM_PHANTOM = 5;
Prim parameter [PRIM_PHANTOM, integer boolean] to get or set whether phantom status is enabled.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `5` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llSetPrimitiveParams([PRIM_PHANTOM, TRUE]); // makes the object phantom...
        
        integer isPhantom = llList2Integer(llGetPrimitiveParams([PRIM_PHANTOM]), 0);
        
        if( isPhantom == 1 )
        {
            llSetText("Object is Phantom", <1, 1, 1>, 1.0);
        }
        
        else
        {
            llSetText("Object is Solid", <1, 1, 1>, 1.0);
        }
    }
}
```

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
* [[llSetStatus]]
* [[llGetStatus]]
### Events
* [[changed]]
### Constants
* [[STATUS_PHANTOM]]
