# [Function](functions): [[integer]] llReturnObjectsByOwner( [[key]] owner, [[integer]] scope );
Returns objects owned by owner within the specified scope (parcel, parcel owner, or region). Requires the PERMISSION_RETURN_OBJECTS permission, and the script owner must own the parcel or be an estate manager/region owner.

   * [[key]] **owner** – UUID of the avatar or group whose objects will be returned.
   * [[integer]] **scope** – OBJECT_RETURN_* scope flag (such as OBJECT_RETURN_PARCEL, OBJECT_RETURN_PARCEL_OWNER, or OBJECT_RETURN_REGION).

### Throttle

Throttled at max parcel land impact capacity region-wide per hour.

If the return value is negative, it represents an [error](https://wiki.secondlife.com/wiki/#) flag.

* Return all objects on the same parcel as the script which are owned by **owner**.
   * The script must be owned by an estate manager or over a parcel owned by the owner of the script.
* Return all objects owned by **owner** which are over parcels owned by the owner of the script.
* Return all objects in the region owned by **owner**.
   * The script must be owned by the estate owner or an estate manager.

## Caveats
   * Requires the `PERMISSION_RETURN_OBJECTS` permission.
* Parcel owner, estate owner and estate managers can not have their objects returned by this method.
* Objects which are owned by the group the land is set to will not be returned by this method.
   * Objects owned by other groups will be returned to their previous owner if the object is transferable. If not transferable they are deleted.

## Notes
For group-owned land you may want to explicitly code a group owner's key into the script as there is no way to determine if a user is a group owner.

## See Also
### Functions
* [[llReturnObjectsByID]]
   * [[llGetParcelPrimOwners]]
   * [[llDie]]
