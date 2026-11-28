# [Function](functions): [[integer]] llDerezObject( [[key]] id, [[integer]] flags );
Derezzes (deletes or returns) a targeted object in the region previously rezzed by a script in this linkset, returning TRUE on success or FALSE on failure.

   * [[key]] **id** – UUID of the object in the region to derez.
   * [[integer]] **flags** – Derez behavior flags matching DEREZ_* constants.

Deletes, or marks temp, an object that was previously rezzed by this script. The object's root prim must have been previously rezzed from a script within this object. 
If the object is successfully deleted this function returns TRUE, if it fails for any reason it returns FALSE.

| Constant | Value | Description |
| :--- | :--- | :--- |
| [DEREZ_DIE](https://wiki.secondlife.com/wiki/DEREZ_DIE) | 0 | Immediately delete the object. |
| [DEREZ_MAKE_TEMP](https://wiki.secondlife.com/wiki/DEREZ_MAKE_TEMP) | 1 | Mark the object as temporary so that the simulator will remove the object at a later time. |
| [DEREZ_TO_INVENTORY](https://wiki.secondlife.com/wiki/DEREZ_TO_INVENTORY) | 2 | Returns the targeted object to derezzer's inventory and saves its current state. |

## Caveats
* The targeted object's rezzer must be the same as the object hosting this script
* The target must not be an attachment
* The target must be copyable
* The target's owner must be the same as the script's owner.
* When marking an object as temporary, the object must not contribute to the navmesh.
* When using DEREZ_TO_INVENTORY there are a few other restrictions:
   * The derezzer must not be an attachment.
   * The derezzer must be modifiable.
   * The object in the derezzer's inventory must still exist.
   * The object in the derezzer's inventory must not be a coalesced object.
