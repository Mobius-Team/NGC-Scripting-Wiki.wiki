# [Function](functions): [[integer]] llGetUnixTime();
Returns an integer representing the current Unix timestamp (the number of seconds elapsed since 00:00:00 Jan 1, 1970 UTC).

## Caveats
* Time codes outside 1901-12-13 20:45:52 UTC and 2038-01-19 03:14:08 UTC cannot be represented in LSL due to its use of signed 32-bit integers for Unix times. Scripts that rely on this function after January 19, 2038 may have logical errors.
   * Consider [[llGetTimestamp]] instead, which will correctly report time through 2038.
   * Lua scripts (not including LSL scripts compiled for the Luau VM) do not have this limitation with `os.time()`, since it returns a 64-bit number and will correctly represent time through the likely heat death of the universe.

## Examples
### Example 1
```LSL
// Reset tracker
integer BOOT_TIME;
default
{
    state_entry()
    {
        BOOT_TIME = llGetUnixTime(); 
        llSetTimerEvent(0.1);
    }
    
    timer()
    {
        llSetText((string)(llGetUnixTime() - BOOT_TIME) + " Seconds since boot.\n\n ", <1,0,0>, 1.0);
        llSetTimerEvent(1);
    }
}
```

## Notes
### Helper Functions:

## See Also
### Functions
* [[llGetTimestamp]] – Human Readable UTC Date and time
   * [[llGetDate]] – Human Readable UTC Date
   * [[llGetTime]] – Elapsed script-time.
