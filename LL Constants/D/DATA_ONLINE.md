# [Constant](constants): [[integer]] DATA_ONLINE = 1;
Used with [[llRequestAgentData]] to return whether the requested agent is online (returns an integer boolean string: [[TRUE]] if online, [[FALSE]] if offline).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `1` |
| Used with | [[llRequestAgentData]] |

## Examples
### Example 1
```LSL
key queryID; // the id key 

default
{
    state_entry()
    {
        key id = llGetOwner(); // get the owner key
        queryID = llRequestAgentData( id, DATA_ONLINE ); // returns if the owner is online or not
    }
    
    dataserver( key query, string info )
    {
        // find the correct query id
        if( query == queryID )
        {
            string message;
            
            // convert the info to an actual message
            if( info == "1" ) 
            {
                message = "Online";
            }
            
            else if( info == "0" )
            {
                message = "Offline";
            }
            
            // display that they are online or offline in owner say.
            llOwnerSay( "The owner of this object is: " + message );
        }
    }
}
```

## See Also
### Functions
* [[llRequestAgentData]]
### Events
* [[dataserver]]
