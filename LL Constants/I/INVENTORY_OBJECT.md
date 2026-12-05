# [Constant](constants): [[integer]] INVENTORY_OBJECT = 6;
Used with inventory functions to filter or retrieve items of the OBJECT type.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `6` |
| Used with | [[llGetInventoryName]], [[llGetInventoryNumber]] |

## Examples
### Example 1
```LSL
//Give an object from prim's contents to anyone touching this object
default
{
    touch_start(integer total_number)
    {
        // get the UUID of the person touching this object
        key user = llDetectedKey(0);
        // Give them the first object found in the object's contents
        llGiveInventory(user, llGetInventoryName(INVENTORY_OBJECT, 0) );
    }
}
```

## See Also
### Functions
* [[llGetInventoryType]]
* [[llGetInventoryNumber]]
* [[llGetInventoryName]]
### Constants
* [[INVENTORY_ALL]]
* [INVENTORY NONE](https://wiki.secondlife.com/wiki/INVENTORY_NONE)
* [INVENTORY ANIMATION](https://wiki.secondlife.com/wiki/INVENTORY_ANIMATION)
* [INVENTORY BODYPART](https://wiki.secondlife.com/wiki/INVENTORY_BODYPART)
* [INVENTORY CLOTHING](https://wiki.secondlife.com/wiki/INVENTORY_CLOTHING)
* [INVENTORY GESTURE](https://wiki.secondlife.com/wiki/INVENTORY_GESTURE)
* [INVENTORY LANDMARK](https://wiki.secondlife.com/wiki/INVENTORY_LANDMARK)
* [INVENTORY NOTECARD](https://wiki.secondlife.com/wiki/INVENTORY_NOTECARD)
* [INVENTORY SCRIPT](https://wiki.secondlife.com/wiki/INVENTORY_SCRIPT)
* [INVENTORY SETTING](https://wiki.secondlife.com/wiki/INVENTORY_SETTING)
* [INVENTORY SOUND](https://wiki.secondlife.com/wiki/INVENTORY_SOUND)
* [INVENTORY TEXTURE](https://wiki.secondlife.com/wiki/INVENTORY_TEXTURE)
