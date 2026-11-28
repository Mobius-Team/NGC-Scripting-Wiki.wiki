# [Function](functions): [[string]] llGetInventoryAcquireTime( [[string]] item );
Returns the time when the item was placed in the prim's inventory, as a UTC timestamp string of the form "YYYY-MM-DDThh:mm:ssZ"

   * [[string]] **item** – Name of the item in the prim's inventory.

## Caveats
* This function currently returns an ISO timestamp that is missing milliseconds. It is recommended that you code your applications in preparation of millisecond support being added at a later date.
* Using [[llListSort]] to sort a list of timestamps that both include and exclude milliseconds will have undesired results. ".000000" will first have to be inserted into timestamps missing milliseconds.
* Changing the contents of a script or notecard (or recompiling a script) does not change its acquire time.

## Examples
### Example 1
If there is no other item in the inventory, you get the timestamp from the script itself.

```LSL
default
{
    state_entry()
    {
        llSay(0, "Hello, Avatar!");
    }

    touch_start(integer total_number)
    {
        string item = llGetInventoryName(INVENTORY_ALL, 0); // 0 means the first item in prim's inventory.
        string timestamp = llGetInventoryAcquireTime(item);
        
        llSay(0, "Timestamp for: " + item + " - " + timestamp); // output
    }
}
```

## See Also
### Functions
* [[llGetTimestamp]] – Returns the current timestamp using the same format
   * [[llGetInventoryCreator]] – Returns the inventory item's creator
   * [[llGetInventoryName]] – Returns the inventory item's name
   * [[llGetInventoryType]] – Tests to see if an inventory item exists and returns its type
   * [[llGetInventoryNumber]] – Returns the number of items of a specific type in inventory
   * [[llGetInventoryPermMask]] – Returns the inventory item's permissions
   * [[llGetInventoryKey]] – Returns the inventory item's [UUID](https://wiki.secondlife.com/wiki/UUID) (if full perm)
