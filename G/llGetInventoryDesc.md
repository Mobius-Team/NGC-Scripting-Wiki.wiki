# [Function](functions): [[string]] llGetInventoryDesc( [[string]] item );
Returns the description string of the specified inventory item.

   * [[string]] **item** – Name of the item in the prim's inventory.

## Caveats
* If **item** has no description an empty string is returned.

## Examples
### Example 1
Add an object to a prims inventory, as well as this script, in order to get the name of the creator.

```LSL
default
{
    touch_start(integer total_number)
    {
        integer count = llGetInventoryNumber(INVENTORY_ALL);
        integer index;
        for (index = 0; index < count; ++index)
        {
            string name = llGetInventoryName(INVENTORY_ALL, index);
            string desc = llGetInventoryDesc(name);
            
            llSay(0, "Item: \"" + name + "\" -- \"" + desc + "\"");
        }
    }
}
```

## See Also
### Functions
* [[llGetInventoryAcquireTime]] – Returns the time the item was added to the prim's inventory
   * [[llGetInventoryName]] – Returns the inventory item's name
   * [[llGetInventoryType]] – Tests to see if an inventory item exists and returns its type
   * [[llGetInventoryNumber]] – Returns the number of items of a specific type in inventory
   * [[llGetInventoryPermMask]] – Returns the inventory item's permissions
   * [[llGetInventoryKey]] – Returns the inventory item's [UUID](https://wiki.secondlife.com/wiki/UUID) (if full perm)
