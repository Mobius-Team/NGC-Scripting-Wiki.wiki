# [Function](functions): [[integer]] llGiveAgentInventory( [[key]] agent, [[string]] folder, [[list]] items, [[list]] options );
Gives the specified inventory items to the agent as a new folder named folder, as permitted by the permissions system. Customizes the transfer using options.

   * [[key]] **agent** – UUID of the target agent in the same region.
   * [[string]] **folder** – Name of the destination folder to be created
   * [[list]] **items** – The names of the items in the prim's inventory to transfer.
   * [[list]] **options** – A list of options to configure the inventory transfer.

* The target must be an avatar in the same region as the sending object, or must have recently been in the region.
* Places the inventory items in a newly created folder in the avatar's inventory (even if there is a folder by the same name, a new one is created).
* If a path of root folders has been specified, the function will ensure that those folders exist but will not recreate them if they already exist.

## Caveats
   * This function causes the script to sleep for 3 seconds.
* Any no-copy items in **inventory** will be excluded from transfer.
* Any no-transfer items in **inventory** will be excluded from transfer if **agent** is not the script owner.

## Examples
### Example 1
In this example, the object inventory needs to contain two objects named *Item 1* and *Item 2*. The destination folder will be named *Destination Folder* and will be created under the main folder *Objects*, in the sub-folder *Subfolder*. If *Subfolder* does not exist, it will be created.

If the object gets touched for a second time, the sub-folder *Subfolder* will **not** be duplicated, however the destination folder *Destination Folder* **will** be duplicated.

If *Item 1* and/or *Item 2* do not exist, the transfer will silently fail partially or completely.

```LSL
default
{
    touch_start(integer total_number)
    {
        llGiveAgentInventory(llDetectedKey(0), "Destination Folder", ["Item 1","Item 2"], [TRANSFER_DEST, "Objects|Subfolder"] );
    }
}
```

## See Also
### Functions
* [[llGiveInventory]]
   * [[llGiveInventoryList]]
### Events
* [changed](https://wiki.secondlife.com/wiki/changed)
