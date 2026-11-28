# [Function](functions): [[integer]] llGetStartParameter();
Returns an integer representing the start/rez parameter passed to the object on creation (returns 0 if rezzed by an agent).

* If the script was loaded with [[llRemoteLoadScriptPin]] then that start parameter is returned.
* If the containing object was rezzed by [[llRezObjectWithParams]] or [[llRezObject]] or [[llRezAtRoot]] then the return is the [on_rez](https://wiki.secondlife.com/wiki/on_rez) parameter.
* If the containing object was manually rezzed, by dragging from inventory, the start parameter is 0.

## Caveats
* The start parameter does not survive region restarts (SVC-2251) or region change (SVC-3258, crossing or teleport).
* If the script is reset (using [[llResetScript]] or other means), the start parameter is set to 0.

## Examples
### Example 1
```LSL
default
{
    on_rez(integer param)
    {
        llOwnerSay("rezzed with the number " + (string)param);
    }
    state_entry()
    {
        integer i = llGetStartParameter();
        if (i)
        {
            llOwnerSay("I was given the number " + (string)i + " when I was rezzed");
        }
        else
        {
            llOwnerSay("rezzed from inventory (or rezzed/loaded with 0)");
        }
    }
}
```

## See Also
### Functions
* [[llGetStartString]] – Modern alternative that allows passing even more data.
   * [[llRemoteLoadScriptPin]] – Used to load a script into a remote prim
   * [[llRezObject]] – Used to rez an object at the center of mass
   * [[llRezAtRoot]] – Used to rez an object at the root
### Events
* [on_rez](https://wiki.secondlife.com/wiki/on_rez)
