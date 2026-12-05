# [Constant](constants): [[integer]] CHANGED_SHAPE = 0x4;
Prim base shape ([[PRIM_TYPE]], such as box, prism, torus, taper, twist, or cut) has changed.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x4` (4) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        if (change & CHANGED_SHAPE) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The prim's shape has changed.");
        }
    }
}
```

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llSetLinkPrimitiveParamsFast]]
* [[llGetPrimitiveParams]]
* [[llGetLinkPrimitiveParams]]
### Events
* [[changed]]
### Constants
* [[PRIM_TYPE]]
