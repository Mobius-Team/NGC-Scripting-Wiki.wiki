# [Constant](constants): [[integer]] OBJECT_STREAMING_COST = 15;
Flag used with [[llGetObjectDetails]] to get the streaming (download) cost of the object.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `15` |
| Used with | [[llGetObjectDetails]] |

## Examples
### Example 1
```LSL
getStreamingCost( key id )
{
    list downloadWeight = llGetObjectDetails( id, [OBJECT_STREAMING_COST] );
    
    llSetText( "Download (streaming) cost\n" + llList2String( downloadWeight, 0 ), 
        <1, 0, 0>, 1.0 );
}

default
{
    state_entry()
    {
        llSetMemoryLimit( 6000 ); // set memory limit 
        
        getStreamingCost( llGetOwner() ); // get the streaming cost of the owner
    }

    touch_start(integer total_number)
    {
        getStreamingCost( llDetectedKey(0) ); // the person that touched the box streaming weight
    }
}
```

## See Also
### Functions
* [[llGetObjectDetails]]
