# [Function](functions): [[string]] llGetStartString();
Returns the initialization string passed to the object's root prim on rez with [[llRezObjectWithParams]] (via REZ_PARAM_STRING; returns an empty string if rezzed by an agent).

* If the containing object was manually rezzed, by dragging from inventory, the start string is blank.
* This function reads the start string of the object's root prim.
* Child prims of objects rezzed via llRezObjectWithParams() have an empty start string.

## Caveats
* Start string survives script resets, region crosses and region restarts.

## Examples
### Example 1
```LSL
default
{
    on_rez(integer param)
    {
        llOwnerSay("rezzed with the number " + (string)param + " and a start string of \"" + llGetStartString() + "\"");
    }
    state_entry()
    {
        string s = llGetStartString();
        llOwnerSay("I was given the string \"" + s + "\" when I was rezzed");
    }
}
```

## See Also
### Functions
* [[llRezObjectWithParams]]
   * [[llGetStartParameter]]
### Events
* [on_rez](https://wiki.secondlife.com/wiki/on_rez)
