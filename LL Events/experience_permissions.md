# [Event](events): experience_permissions( [[key]] agent_id ){ ; }
Triggered when the agent specified by agent_id approves an experience permissions request (interactively or automatically if previously approved).

* [[key]] **agent_id** – UUID of the avatar approving experience permissions.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        llRequestExperiencePermissions(llDetectedKey(0), "");
    }

    experience_permissions(key agent_id)
    {
        llSay(0, "Experience permissions granted for " + (string)agent_id);
    }

    experience_permissions_denied(key agent_id, integer reason)
    {
        llSay(0, "Experience permissions denied for " + (string)agent_id + " due to reason #" + (string)reason);
    }
}
```

## See Also
### Functions
[[llRequestExperiencePermissions]]
### Events
[[experience_permissions_denied]]
