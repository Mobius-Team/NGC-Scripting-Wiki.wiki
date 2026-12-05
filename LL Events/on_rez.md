# [Event](events): on_rez( [[integer]] start_param ){ ; }
Triggered when the object is rezzed into the world (by a script or user). Passes start_param from the rezzing call (or 0 if rezzed from inventory). Also triggers on attachments during login or when attached from inventory.

* [[integer]] **start_param** – Integer start parameter passed from the rezzing call.

## Caveats
* If an object is rezzed by another object then the [[object_rez]] event in the parent object does not trigger at the same time as the on_rez event in the child object and the order of the events is not guaranteed. See the examples in [[object_rez]] for how to reliably establish communications between objects when rezzing.

## Examples
### Example 1
```LSL
default
{
    on_rez(integer start_param)
    {
        // Restarts the script every time the object is rezzed
        llResetScript(); 
    }
}
```

## Notes
### [[state_entry]] & [[on_rez]]

[[state_entry]] will be triggered prior to [[on_rez]] if [[state_entry]] has not been run prior.

### [[on_rez]] & [[attach]]

[[on_rez]] will be triggered prior to [[attach]] when attaching from inventory or during login.

### [[on_rez]] & slow events

If the script was already processing an event at rez time, [[on_rez]] does not **not** trigger until the current event handler is completed. (same with [[attach]])

## See Also
### Functions
* [[llGetStartParameter]]
* [[llRezObject]]
* [[llRezAtRoot]]
### Events
* [[object_rez]] – triggered when this object rezzes an object from inventory
* [[state_entry]] – triggered during script startup, reset and state change
