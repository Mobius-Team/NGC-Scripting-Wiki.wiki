# [Function](functions): [[list]] llGetParcelDetails( [[vector]] pos, [[list]] params );
Returns a list containing the requested parcel details specified by params (retrieved in the same order) for the parcel at the vector pos.

   * [[vector]] **pos** – Position vector in region coordinates (only the X and Y components are used).
   * [[list]] **params** – A list of PARCEL_DETAILS_* flags specifying the attributes to retrieve.

Both **x** and **y** components of **pos** are clamped to the range [0.0, 256.0], the **z** component is ignored.

## Caveats
* This cannot be used to get the parcel details of parcels in neighboring regions.

## Examples
### Example 1
A very simple example to return the parcel name and description for the current parcel.

```LSL
default
{
    touch_start(integer total_number)
    {
        list details = llGetParcelDetails(llGetPos(), [PARCEL_DETAILS_NAME, PARCEL_DETAILS_DESC]);
        
        llSay(0, "Local Parcel Name:" + llList2String(details ,0));
        llSay(0, "Local Parcel Desc:" + llList2String(details ,1));
    }
}
```

## See Also
### Functions
* [[llGetParcelFlags]]
   * [[llGetRegionFlags]]
   * [[llGetRegionName]]
   * [[llRequestSimulatorData]]
   * [[llGetObjectDetails]]
