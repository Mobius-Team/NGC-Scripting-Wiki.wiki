# [Function](functions): [[key]] llGetInventoryCreator( [[string]] item );
Returns the key (UUID) of the creator of the specified inventory item.

   * [[string]] **item** – Name of the item in the prim's inventory.

## Caveats
* If **item** has multiple creators, then this function will return [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY). (e.g. if an object created by Lex contained a script created by Strife). See SVC-6985 and SVC-6820 for more information.

## Examples
### Example 1
Add an object to a prims inventory, as well as this script, in order to get the name of the creator.

```LSL
default{
    state_entry(){
        llRequestAgentData(llGetInventoryCreator(llGetInventoryName( INVENTORY_OBJECT, 0)),DATA_NAME);
    }
    
    dataserver(key qid, string data){
        llOwnerSay(data);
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
