# [Function](functions): llListenControl( [[integer]] handle, [[integer]] active );
Enables or disables the listener specified by the integer handle. If active is TRUE, the listener is activated; if FALSE, it is deactivated.

   * [[integer]] **handle** – Integer listener handle returned by [[llListen]].
   * [[integer]] **active** – Boolean. If TRUE, activates the listener; if FALSE, deactivates it.

## Caveats
* On [state](https://wiki.secondlife.com/wiki/state) change or [[script reset|llResetScript]] all listens are removed automaticaly.

## Examples
### Example 1
a small example of an on and off switchable listen by use of llListenControl()

```LSL
integer handle;
integer toggle;
default
{
    state_entry()
    {
        handle = llListen(5, "", NULL_KEY, "");    // Establish a listener to listen to anything on channel 5 ...
        llListenControl(handle, FALSE);            // ... but make the listener inactive for now
        llSetText("not listening", <0.0,0.0,0.0>, 1.0);
    }

    touch_start(integer total_number)
    {
        toggle = !toggle;
        llListenControl(handle, toggle);           // Make the listener active or inactive as required

        if(toggle)
        {
            llSay(0, "now listening on channel 5");
            llSetText("listening on ch 5", <1.0,0.0,0.0>, 1.0);
        }
        else
        {
            llSay(0, "not listening any more");
            llSetText("not listening", <0.0,0.0,0.0>, 1.0);
        }     
    }
    
    listen(integer channel, string name, key id, string message)
    {
        llSay(0, name + " just said " + message);
    }
}
```

## See Also
### Functions
* [[llListen]]
   * [[llListenRemove]]
### Events
* [listen](https://wiki.secondlife.com/wiki/listen)
