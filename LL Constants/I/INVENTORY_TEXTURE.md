# [Constant](constants): [[integer]] INVENTORY_TEXTURE = 0;
Used with inventory functions to filter or retrieve items of the TEXTURE type.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0` |
| Used with | [[llGetInventoryName]], [[llGetInventoryNumber]] |

## Examples
### Example 1
```LSL
//Give a texture to anyone touching this object
default
{
    touch_start(integer total_number)
    {
        // get the UUID of the person touching this object
        key user = llDetectedKey(0);
        // Give them the first texture found in the object's contents
        llGiveInventory(user, llGetInventoryName(INVENTORY_TEXTURE, 0) );
    }
}
```

## See Also
### Functions
* [[llGetInventoryType]]
* [[llGetInventoryNumber]]
* [[llGetInventoryName]]
### Constants
* [[PRIM_TEXTURE]]
* [[INVENTORY_ALL]]
* [INVENTORY NONE](https://wiki.secondlife.com/wiki/INVENTORY_NONE)
* [INVENTORY ANIMATION](https://wiki.secondlife.com/wiki/INVENTORY_ANIMATION)
* [INVENTORY BODYPART](https://wiki.secondlife.com/wiki/INVENTORY_BODYPART)
* [INVENTORY CLOTHING](https://wiki.secondlife.com/wiki/INVENTORY_CLOTHING)
* [INVENTORY GESTURE](https://wiki.secondlife.com/wiki/INVENTORY_GESTURE)
* [INVENTORY LANDMARK](https://wiki.secondlife.com/wiki/INVENTORY_LANDMARK)
* [INVENTORY NOTECARD](https://wiki.secondlife.com/wiki/INVENTORY_NOTECARD)
* [INVENTORY OBJECT](https://wiki.secondlife.com/wiki/INVENTORY_OBJECT)
* [INVENTORY SCRIPT](https://wiki.secondlife.com/wiki/INVENTORY_SCRIPT)
* [INVENTORY SETTING](https://wiki.secondlife.com/wiki/INVENTORY_SETTING)
* [INVENTORY SOUND](https://wiki.secondlife.com/wiki/INVENTORY_SOUND)
* [INVENTORY MATERIAL](https://wiki.secondlife.com/wiki/INVENTORY_MATERIAL)
