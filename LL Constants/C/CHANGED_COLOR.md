# [Constant](constants): [[integer]] CHANGED_COLOR = 0x2;
Object's Blinn-Phong color or alpha parameters have changed.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x2` (2) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {

        if (change & CHANGED_COLOR) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The color or alpha changed.");
        }
    }
}
```

## See Also
### Functions
* [[llSetAlpha]] – Sets the prim's alpha
* [[llSetColor]] – Sets the prim's color
* [[llSetPrimitiveParams]] – Sets the prim's parameters
* [[llSetLinkAlpha]] – Sets link's alpha
* [[llSetLinkColor]] – Sets link's color
* [[llSetLinkPrimitiveParams]] – Sets link's parameters
### Events
* [[changed]]
### Constants
* [[PRIM_COLOR]]
