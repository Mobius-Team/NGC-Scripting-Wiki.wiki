# [Function](functions): llSensorRemove();
Removes the periodic sensor previously configured by [[llSensorRepeat]].

There are no parameters or return value for this function, as only one [[llSensorRepeat]] can be specified per script.

## Caveats
* If called within the [sensor](https://wiki.secondlife.com/wiki/sensor) event then it also removes all of the sensor data that is accessed by the detection functions.

## Examples
### Example 1
The following basic example shows an object that when touched starts scanning for avatars in 10m every 30 seconds, and stops as soon as at least one is found, and returns their name.

```LSL
default {
    touch_start(integer x) {
        llSensorRepeat("", NULL_KEY, AGENT, 10.0, PI, 30.0);
    }
 
    sensor(integer x) {
        llSay(0, llDetectedName(0) + " was found first!");
        llSensorRemove();
    }
}
```

## See Also
### Functions
* [[llSensorRepeat]] – Scans for agents or objects every time period
   * [[llSensor]] – Runs a sensor once
### Events
* [sensor](https://wiki.secondlife.com/wiki/sensor) – Triggered when a sensor detects something
   * [no_sensor](https://wiki.secondlife.com/wiki/no_sensor) – Triggered when a sensor detects nothing
