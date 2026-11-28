# [Function](functions): llTeleportAgentHome( [[key]] avatar );
Teleports the avatar (who must be standing on land owned by the script owner) directly to their designated home location without warning (similar to a God Summons).

   * [[key]] **avatar** – UUID of the avatar to teleport.

## Caveats
   * This function causes the script to sleep for 5 seconds.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        // floattext is red and opaque
        llSetText("Don't touch me!", <1.0, 0.0, 0.0>, 1.0);
    }

    touch_start(integer num_detected)
    {
        key id = llDetectedKey(0);

        llTeleportAgentHome(id);
    }
}
```

## See Also
### Functions
* [[llEjectFromLand]]
   * [[llTeleportAgent]]
   * [[llTeleportAgentGlobalCoords]]
