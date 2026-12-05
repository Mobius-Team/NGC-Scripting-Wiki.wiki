# [Constant](constants): [[integer]] CHANGED_ALLOWED_DROP = 0x40;
Object inventory changed because a user other than the owner (or the owner if the object is no-mod) added an item. This is only possible if enabled via [[llAllowInventoryDrop]].

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x40` (64) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llAllowInventoryDrop(TRUE); // With this set to FALSE the drop (on a no mod object) will not be allowed.
    }                               // This means the allowance may be revoked by use of llAllowInventoryDrop(FALSE).
    changed(integer change)
    {
        if (change & CHANGED_ALLOWED_DROP) // note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The inventory has changed as a result of a user without mod permissions "+
                       "dropping an item on the prim and it being allowed by the script.");
        }
    }
}
```

## See Also
### Functions
* [[llAllowInventoryDrop]]
### Events
* [[changed]]
### Constants
* [[CHANGED_INVENTORY]]
