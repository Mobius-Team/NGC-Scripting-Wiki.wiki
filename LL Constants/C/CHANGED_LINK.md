# [Constant](constants): [[integer]] CHANGED_LINK = 0x20;
Number of prims making up the object or avatars seated on it has changed. Also occurs when duplicating a linked object or when a prim changes type or shape. Does not trigger on attach/detach, sit/unsit in attachments, or single prim duplication.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x20` (32) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        if (change & CHANGED_LINK) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The number of links have changed.");
        }
    }
}
```

## See Also
### Functions
* [[llAvatarOnSitTarget]]
* [[llBreakAllLinks]]
* [[llBreakLink]]
* [[llCreateLink]]
* [[llSitTarget]]
* [[llUnSit]]
### Events
* [[changed]]
### Constants
* [[PERMISSION_CHANGE_LINKS]]
