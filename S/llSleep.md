# [Function](functions): llSleep( [[float]] sec );
Puts the script to sleep for sec seconds (at least until the next server-frame, ~0.02222 seconds). The script is inactive during this time. If sec is 0.0 or less, the script does not sleep.

   * [[float]] **sec** – Duration in seconds to put the script to sleep.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llSay(0, "I going to take a nap for 5 seconds.");
        llSleep(5.0);
        llSay(0, "I feel so refreshed!");
    }
}
```
### Example 2
```LSL
default
{
    state_entry()
    {
        llOwnerSay("Time between sleeps:");

        integer loops = 10;
        float last_time = 0.0;

        llResetTime();
        llSleep(0.02);

        while (--loops)
        {
            float time = llGetTime();
            llOwnerSay((string)(time - last_time));
            last_time = time;
            llSleep(0.0); // Try a value above zero
        }
    }
}
```

## See Also
### Functions
* [[llSetTimerEvent]]
### Events
* [timer](https://wiki.secondlife.com/wiki/timer)
