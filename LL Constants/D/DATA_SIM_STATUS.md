# [Constant](constants): [[integer]] DATA_SIM_STATUS = 6;
Used with [[llRequestSimulatorData]] to return the simulator status as a string.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `6` |
| Used with | [[llRequestSimulatorData]] |

## Examples
### Example 1
```LSL
key queryData;

default
{
    // querry immediately for simulator data on current status of sim.
    state_entry()
    {
        queryData = llRequestSimulatorData( llGetRegionName(), DATA_SIM_STATUS );
    }
    
    // if another owner or the region changes where the script operates in reset script
    changed( integer isChanged )
    {
        if( isChanged & CHANGED_REGION )
        {
            llResetScript();
        }
        
        if( isChanged & CHANGED_OWNER )
        {
            llResetScript();
        }
    }
    
    // how to handle the query information.
    dataserver( key queryID, string info )
    {
        if( queryID == queryData )
        {
            // output to upper case characters the current state of the sim. 
            llOwnerSay( "This region is currently: " + llToUpper(info) );
        }
    }
}
```

## See Also
### Functions
* [[llRequestSimulatorData]]
### Events
* [[changed]] – -->
### Constants
<!---->
