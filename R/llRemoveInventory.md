# [Function](functions): llRemoveInventory( [[string]] item );
Permanently deletes the named inventory item from the prim's inventory.

   * [[string]] **item** – Name of the item in the prim's inventory to remove.

## Caveats
* If the current script is removed it will continue to run for a short period of time after this call.
* With multiple executions an llSleep(0.1) after llRemoveInventory will allow edit window contents to refresh correctly and avoid errors on phantom contents.
* llRemoveInventory will not trigger a changed event.

## Examples
### Example 1
```LSL
// Remove the current script from the object

default
{
    state_entry()
    {
        llRemoveInventory(llGetScriptName());
    }
}
```
### Example 2
```LSL
// user-function to include in your script
// deletes all other contents of any type except the script itself
delete_all_other_contents()
{
    string thisScript = llGetScriptName();
    string inventoryItemName;

    integer index = llGetInventoryNumber(INVENTORY_ALL);
    while (index)
    {
        --index;        // (faster than index--;)

        inventoryItemName = llGetInventoryName(INVENTORY_ALL, index);

        if (inventoryItemName != thisScript)   
            llRemoveInventory(inventoryItemName);     
    }
}

default
{
    state_entry()
    {
        delete_all_other_contents();
    }
}
```
