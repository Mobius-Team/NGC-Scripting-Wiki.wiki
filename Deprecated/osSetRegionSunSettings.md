# [Function](functions): osSetRegionSunSettings( [[integer]] useEstateSun, [[integer]] sunFixed, [[float]] sunHour );
This does nothing on 0.9.2.

Sets the Sun parameters for the Region.  

The useEstateSun flag enables/disables synchronization with the Sun settings for the Estate.
  
sunFixed determines whether the Sun will remain fixed in place or proceed through its cycle.

sunHour determines the time of day the Sun will be set to.

|  |  |
| :---: | :---- |
| Threat Level | Nuisance |
| Permissions | *No permissions specified* |
| Extra Delay | *No function delay specified* |

## Examples
### Example 1
```LSL
 default
 {
   state_entry( )
   {
           osSetRegionSunSettings( FALSE, TRUE, 12.0 );
               //Sets the region/ terrain-tab to non-estate, fixed-sun and at dusk settings.
   }
 }
```

---
