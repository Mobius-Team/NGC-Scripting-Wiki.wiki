# [Function](functions): [[integer]] llGetInventoryPermMask( [[string]] item, [[integer]] group );
Returns the specified item's permission flags for the specified group.

   * [[string]] **item** – Name of the item in the prim's inventory.
   * [[integer]] **group** – MASK_* group (e.g., MASK_BASE, MASK_OWNER, MASK_GROUP, MASK_EVERYONE, or MASK_NEXT) to get.

## Caveats
* Note that including the [MASK_COMBINED](https://wiki.secondlife.com/wiki/MASK_COMBINED) bit does not impact the output of this function, as the combined permissions are the only accessible permissions for inventory items.

## Examples
### Example 1
```LSL
if ((permsYouHave & permsYouWant) == permsYouWant)
    llSay(PUBLIC_CHANNEL, "You have the perms you want.");
else
    llSay(PUBLIC_CHANNEL, "You don't have the perms you want.");
```
### Example 2
```LSL
integer ownerPerms = llGetInventoryPermMask("inventory item name goes here", MASK_OWNER);
integer copyAndModPerms = PERM_COPY | PERM_MODIFY;

if ((ownerPerms & copyAndModPerms) == copyAndModPerms)
    llSay(PUBLIC_CHANNEL, "Owner has copy & modify perms.");
else
    llSay(PUBLIC_CHANNEL, "Owner does not have copy & modify perms.");
```
### Example 3
```LSL
string getPermsAsReadableString(integer perm)
{
    integer fullPerms = PERM_COPY | PERM_MODIFY | PERM_TRANSFER;
    integer copyModPerms = PERM_COPY | PERM_MODIFY;
    integer copyTransPerms = PERM_COPY | PERM_TRANSFER;
    integer modTransPerms = PERM_MODIFY | PERM_TRANSFER;
 
    string output = " perms: ";

    if ((perm & fullPerms) == fullPerms)
        output += "full";
    else if ((perm & copyModPerms) == copyModPerms)
        output += "copy & modify";
    else if ((perm & copyTransPerms) == copyTransPerms)
        output += "copy & transfer";
    else if ((perm & modTransPerms) == modTransPerms)
        output += "modify & transfer";
    else if ((perm & PERM_COPY) == PERM_COPY)
        output += "copy";
    else if ((perm & PERM_TRANSFER) == PERM_TRANSFER)
        output += "transfer";
    else
        output += "none";

    //  Remember, items in Second Life must have either
    //  PERM_COPY or PERM_TRANSFER when "talking about"
    //  owner perms or perms for next owner.

    return  output;
}

default
{
    state_entry()
    {
        string inventoryItemName = "inventory item name goes here";

        integer basePerms      = llGetInventoryPermMask(inventoryItemName, MASK_BASE);
        integer ownerPerms     = llGetInventoryPermMask(inventoryItemName, MASK_OWNER);
        integer nextOwnerPerms = llGetInventoryPermMask(inventoryItemName, MASK_NEXT);
        integer groupPerms     = llGetInventoryPermMask(inventoryItemName, MASK_GROUP);
        integer everyonePerms  = llGetInventoryPermMask(inventoryItemName, MASK_EVERYONE);

        llSay(0, "/me [" + inventoryItemName
            + "]: base" + getPermsAsReadableString(basePerms));
        llSay(0, "/me [" + inventoryItemName
            + "]: owner" + getPermsAsReadableString(ownerPerms));
        llSay(0, "/me [" + inventoryItemName
            + "]: next owner" + getPermsAsReadableString(nextOwnerPerms));
        llSay(0, "/me [" + inventoryItemName
            + "]: group" + getPermsAsReadableString(groupPerms));
        llSay(0, "/me [" + inventoryItemName
            + "]: everyone" + getPermsAsReadableString(everyonePerms));
    }
}
```
### Example 4
To test for the opposite (e.g. to see if something is NOT copy):

```LSL
    if (!(PERM_COPY & llGetInventoryPermMask(myitem, MASK_OWNER)))
        llSay(PUBLIC_CHANNEL, "/me [" + myitem + "]: owner doesn't have copy perms.");
```
### Example 5
To remind the next owner what permissions to set before selling on
choose which need to be set;

```LSL
CheckPerms()
{        
    string item = llGetScriptName();
    integer nextOwnerPerms = llGetInventoryPermMask(item, MASK_NEXT);

    if(PERM_COPY & nextOwnerPerms)
        llOwnerSay("Set no copy");

    if(PERM_MODIFY & nextOwnerPerms)
        llOwnerSay("Set no mod");

    if(PERM_TRANSFER & nextOwnerPerms)
        llOwnerSay("Set no transfer");
}
 
default
{
    on_rez(integer start_param)
    {
        llResetScript();
    }

    state_entry()
    {
        if(llGetOwner() != llGetInventoryCreator(llGetScriptName()))
            CheckPerms();
    }
}
```

## Notes
* In effect, the perms for articles published on this Wiki are [PERM_COPY](https://wiki.secondlife.com/wiki/PERM_COPY) and [PERM_TRANSFER](https://wiki.secondlife.com/wiki/PERM_TRANSFER) until you log in, then [PERM_MODIFY](https://wiki.secondlife.com/wiki/PERM_MODIFY), [PERM_MOVE](https://wiki.secondlife.com/wiki/PERM_MOVE), [PERM_COPY](https://wiki.secondlife.com/wiki/PERM_COPY) and [PERM_TRANSFER](https://wiki.secondlife.com/wiki/PERM_TRANSFER).
* The default perms of a newly created script are: Base = [PERM_ALL](https://wiki.secondlife.com/wiki/PERM_ALL), Owner = [PERM_ALL](https://wiki.secondlife.com/wiki/PERM_ALL), Next = [PERM_MOVE](https://wiki.secondlife.com/wiki/PERM_MOVE) or [PERM_TRANSFER](https://wiki.secondlife.com/wiki/PERM_TRANSFER), Group = 0 (none), Everyone = 0 (none). These perms are the same, no matter if the script is created in user inventory or in an object.
   * However, an option in the *[Preferences](https://wiki.secondlife.com/wiki/Preferences_window) > Advanced* menu allows to set the **Default Creation Permissions** of all items that can be created or uploaded in-world.

## See Also
### Functions
* [[llGetObjectPermMask]]
   * [[llGetInventoryAcquireTime]] – Returns the time the item was added to the prim's inventory
   * [[llGetInventoryName]] – Returns the inventory item's name
   * [[llGetInventoryType]] – Tests to see if an inventory item exists and returns its type
   * [[llGetInventoryNumber]] – Returns the number of items of a specific type in inventory
   * [[llGetInventoryKey]] – Returns the inventory item's [UUID](https://wiki.secondlife.com/wiki/UUID) (if full perm)
   * [[llGetInventoryCreator]] – Returns the inventory item's creator
### Articles
* [hex](https://wiki.secondlife.com/wiki/hex)
