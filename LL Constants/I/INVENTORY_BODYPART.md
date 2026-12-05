# [Constant](constants): [[integer]] INVENTORY_BODYPART = 13;
Used with inventory functions to filter or retrieve items of the BODYPART type.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `13` |
| Used with | [[llGetInventoryName]], [[llGetInventoryNumber]] |

## Examples
### Example 1
```LSL
//Gives inventory only to agents with the same active group
default
{
    touch_start(integer total_number)
    {
        integer number = 0;
        do
        {
            if (llDetectedGroup(number)) //same as llSameGroup(llDetectedKey(number)) (with llSameGroup, detected must be in the sim)
                llGiveInventory(llDetectedKey(number), llGetInventoryName(INVENTORY_BODYPART,0));
            else
                llSay(0, "Wrong active group!");
        }while(total_number > ++number);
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
* [INVENTORY CLOTHING](https://wiki.secondlife.com/wiki/INVENTORY_CLOTHING)
* [INVENTORY GESTURE](https://wiki.secondlife.com/wiki/INVENTORY_GESTURE)
* [INVENTORY LANDMARK](https://wiki.secondlife.com/wiki/INVENTORY_LANDMARK)
* [INVENTORY NOTECARD](https://wiki.secondlife.com/wiki/INVENTORY_NOTECARD)
* [INVENTORY OBJECT](https://wiki.secondlife.com/wiki/INVENTORY_OBJECT)
* [INVENTORY SCRIPT](https://wiki.secondlife.com/wiki/INVENTORY_SCRIPT)
* [INVENTORY SETTING](https://wiki.secondlife.com/wiki/INVENTORY_SETTING)
* [INVENTORY SOUND](https://wiki.secondlife.com/wiki/INVENTORY_SOUND)
* [INVENTORY TEXTURE](https://wiki.secondlife.com/wiki/INVENTORY_TEXTURE)
