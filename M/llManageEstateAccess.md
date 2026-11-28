# [Function](functions): [[integer]] llManageEstateAccess( [[integer]] action, [[key]] avatar );
Adds or removes agents from the estate's access or ban lists, or groups from the estate's group access list, specified by the action. Returns TRUE if successful, or FALSE if throttled, if the action/ID is invalid, or if the script owner lacks estate management rights.

   * [[integer]] **action** – An ESTATE_ACCESS_* action flag specifying the operation to perform.
   * [[key]] **avatar** – UUID of the avatar or group to add or remove.

Only works for objects owned by the Estate Owner or an [Estate Manager](https://wiki.secondlife.com/wiki/Estate_Manager). By default, the object owner is notified of every change made using this function.  But if the owner grants [PERMISSION_SILENT_ESTATE_MANAGEMENT](https://wiki.secondlife.com/wiki/PERMISSION_SILENT_ESTATE_MANAGEMENT) to the script, the owner will not be notified.

## Caveats
* Calls are throttled at a rate of 30 calls per 30 seconds.
* [FALSE](https://wiki.secondlife.com/wiki/FALSE) will be returned...
   * if throttled,
   * if object owner doesn't have power to perform **action**,
   * if **avatar** is invalid or null
* If used on [mainland](https://wiki.secondlife.com/wiki/mainland) the message "llManageEstateAccess does not work on mainland" is [[shouted|llShout]] on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL).
* If the object owner is not allowed to manage the estate the message "llManageEstateAccess object owner must manage estate." is [[shouted|llShout]] on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL). -- SRC-233
* If a legit estate manager tries to exceed the max number of entries in the list the call will return [TRUE](https://wiki.secondlife.com/wiki/TRUE) but the operation be truncated at the limit.

## See Also
### Functions
* [[llAddToLandPassList]]
   * [[llAddToLandBanList]]
   * [[llRemoveFromLandBanList]]
   * [[llRemoveFromLandPassList]]
   * [[llResetLandBanList]]
   * [[llResetLandPassList]]
