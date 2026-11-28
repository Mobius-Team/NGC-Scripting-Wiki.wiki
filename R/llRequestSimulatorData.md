# [Function](functions): [[key]] llRequestSimulatorData( [[string]] region, [[integer]] data );
Asynchronously requests data (using a DATA_SIM_* constant) about the region. Triggers a dataserver event and returns a key query handle.

   * [[string]] **region** – Case-sensitive region name.
   * [[integer]] **data** – DATA_SIM_* flag of the requested simulator data.

| **data** Constant | Type | Description |
| :--- | :--- | :--- |

## Caveats
   * This function causes the script to sleep for 1 second.
* There is no DATA_SIM_MAXPRIMS flag (but `[[llGetEnv]]("region_product_name")` returns the region type). [SVC-4921](https://wiki.secondlife.com/wiki/#SVC-4921)

## Examples
### Example 1
Hide objects in PG or unknown regions

```LSL
key         gRateingQuery       =   NULL_KEY        ;

show()
{
    llSetLinkAlpha( LINK_SET, 1.0, ALL_SIDES );
}//show

hide()
{
     llSetLinkAlpha( LINK_SET, 0.0, ALL_SIDES );
}//hide

default
{
    on_rez(integer Setting)
    {
        llResetScript();
    }//on_rez
    
    state_entry()
    {
        gRateingQuery = llRequestSimulatorData( llGetRegionName(), DATA_SIM_RATING );
    }//state_entry
   
    changed(integer ItChanged)
    {
        if (ItChanged & CHANGED_OWNER)      llResetScript();
        if (ItChanged & CHANGED_REGION)     llResetScript();
    }//changed
    
    dataserver(key query_id, string data)
    {
        if (query_id == gRateingQuery)
        {
            if (data == "MATURE" || data == "ADULT")        show();
            else if (data == "UNKNOWN" || data == "PG")     hide();
        }//gRateingQuery
    }//dataserver
    
}//default
```

## Notes
Global Position in meters

## See Also
### Functions
* [[llGetEnv]]
   * [[llGetParcelDetails]]
   * [[llGetParcelFlags]]
   * [[llGetParcelMaxPrims]]
   * [[llGetParcelPrimCount]]
