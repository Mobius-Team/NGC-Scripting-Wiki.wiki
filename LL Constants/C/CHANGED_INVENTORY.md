# [Constant](constants): [[integer]] CHANGED_INVENTORY = 0x1;
Prim inventory has changed by someone who has modification rights to it.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x1` (1) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        if (change & CHANGED_INVENTORY) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The inventory has changed.");
        }
    }
}
```

## See Also
### Functions
* [[llGiveInventory]]
* [[llRemoveInventory]]
* [[llRemoteLoadScriptPin]]
### Events
* [[changed]]
### Constants
* [[CHANGED_ALLOWED_DROP]] – [[llAllowInventoryDrop]]
