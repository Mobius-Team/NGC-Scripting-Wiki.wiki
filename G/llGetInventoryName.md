# [Function](functions): [[string]] llGetInventoryName( [[integer]] type, [[integer]] index );
Returns the name of the inventory item of the specified type (INVENTORY_*) at the specified inventory index.

   * [[integer]] **type** – INVENTORY_* type constant of the item.
   * [[integer]] **index** – Index of the item of that type.

Inventory items are sorted in alphabetical order (not chronological order).

## Examples
### Example 1
### Box Unpacker

```LSL
// Give all prim contents to anyone touching this object,
// But don't give this script itself.

default
{
    touch_start(integer num_detected)
    {
        list    InventoryList;
        integer count = llGetInventoryNumber(INVENTORY_ALL);  // Count of all items in prim's contents
        string  ItemName;
        while (count--)
        {
            ItemName = llGetInventoryName(INVENTORY_ALL, count);
            if (ItemName != llGetScriptName() )  
                InventoryList += ItemName;   // add all contents except this script, to a list
        }
        // Give all the items to the toucher, in a folder named as per this prim's name
        llGiveInventoryList(llDetectedKey(0), llGetObjectName(), InventoryList);
    }
}
```

## Notes
The maximum number of characters for an object inventory item is currently 63 characters.

## See Also
### Functions
* [[llGetInventoryAcquireTime]] – Returns the time the item was added to the prim's inventory
   * [[llGetInventoryNumber]] – Returns the number of items of a specific type in inventory
   * [[llGetInventoryType]] – Tests to see if an inventory item exists and returns its type.
   * [[llGetInventoryCreator]] – Returns the inventory item's creator
   * [[llGetInventoryPermMask]] – Returns the inventory item's permissions
   * [[llGetInventoryKey]] – Returns the inventory item's [UUID](https://wiki.secondlife.com/wiki/UUID) (if full perm)
