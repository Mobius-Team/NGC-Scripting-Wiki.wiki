# [Function](functions): llStopLookAt();
Stops causing the object to look at or point toward a target (canceling [[llLookAt]] or [[llRotLookAt]]).

Use in conjunction llLookAt or llRotLookAt.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llSensorRepeat("", "", AGENT, 20.0, PI, 0.2);
        //Detects avatars
    }
 
    sensor(integer total_number)
    {
        llLookAt( llDetectedPos(0) + <0.0, 0.0, 1.0>, 3.0, 1.0 );
        //Looks at the nearest avatar.
    }
 
    touch_start(integer total_number)
    {
        llStopLookAt();
        llSensorRemove();
        //Stops looking at any avatar and removes the sensor.
    }
}
```

## See Also
### Functions
* llLookAt
* llRotLookAt
