# [Constant](constants): [[integer]] CHANGED_OWNER = 0x80;
Object has changed owners. Triggers in the original object when a user takes it, copies it, or deeds it to a group, and in the new object when it is first rezzed.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x80` (128) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        if (change & CHANGED_OWNER) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The owner of the object has changed.");
        }
    }
}
```

## See Also
### Events
* [[changed]]
