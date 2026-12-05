# [Constant](constants): [[integer]] INVENTORY_GESTURE = 21;
Used with inventory functions to filter or retrieve items of the GESTURE type.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `21` |
| Used with | [[llGetInventoryName]], [[llGetInventoryNumber]] |

## Examples
### Example 1
```LSL
//Gives inventory only to agents with the same active group as the object the script is in is assigned to
default
{
    touch_start(integer total_number)
    {
        key user = llDetectedKey(0);
        if (llDetectedGroup(0) ) //same as llSameGroup(llDetectedKey(0)) (with llSameGroup, detected must be in the sim)
                                 // Mind you, if they're not in the same SIM they shouldn't be trying to touch this object!
            llGiveInventory(user, llGetInventoryName(INVENTORY_GESTURE, 0) );
        else
            llRegionSayTo(user, 0, "Wrong active group!");
    }
}
```

## See Also
### Functions
* [[llGetInventoryType]]
* [[llGetInventoryNumber]]
* [[llGetInventoryName]]
### Constants
* [[INVENTORY_NONE]]
* [INVENTORY ALL](https://wiki.secondlife.com/wiki/INVENTORY_ALL)
* [INVENTORY ANIMATION](https://wiki.secondlife.com/wiki/INVENTORY_ANIMATION)
* [INVENTORY BODYPART](https://wiki.secondlife.com/wiki/INVENTORY_BODYPART)
* [INVENTORY CLOTHING](https://wiki.secondlife.com/wiki/INVENTORY_CLOTHING)
* [INVENTORY LANDMARK](https://wiki.secondlife.com/wiki/INVENTORY_LANDMARK)
* [INVENTORY NOTECARD](https://wiki.secondlife.com/wiki/INVENTORY_NOTECARD)
* [INVENTORY OBJECT](https://wiki.secondlife.com/wiki/INVENTORY_OBJECT)
* [INVENTORY SCRIPT](https://wiki.secondlife.com/wiki/INVENTORY_SCRIPT)
* [INVENTORY SETTING](https://wiki.secondlife.com/wiki/INVENTORY_SETTING)
* [INVENTORY SOUND](https://wiki.secondlife.com/wiki/INVENTORY_SOUND)
* [INVENTORY TEXTURE](https://wiki.secondlife.com/wiki/INVENTORY_TEXTURE)
### Articles
* [Gestures](https://wiki.secondlife.com/wiki/Gestures)
