# [Constant](constants): [[integer]] PRIM_PHYSICS = 3;
Prim parameter [PRIM_PHYSICS, integer boolean] to get or set whether the object responds to Second Life physics.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `3` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Caveats
* calls to set PRIM_PHYSICS in attachments fail silently

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llSetPrimitiveParams([PRIM_PHYSICS, TRUE]); // makes the object physical...
        
        integer isPhysical = llList2Integer(llGetPrimitiveParams([PRIM_PHYSICS]), 0);
        
        if( isPhysical == 1 )
        {
            llSetText("Object is Physical", <1, 1, 1>, 1.0);
        }
        
        else
        {
            llSetText("Object is non-Physical", <1, 1, 1>, 1.0);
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
### Constants
* [[STATUS_PHYSICS]]
