# [Function](functions): [[integer]] llReplaceAgentEnvironment( [[key]] agent_id, [[float]] transition, [[string]] environment );
![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png)
Replaces the region and parcel environment seen by the specified agent_id as part of an experience, transitioning the settings over transition seconds. Passing NULL_KEY or an empty string for environment restores defaults.

   * [[key]] **agent_id** – UUID of an agent in the region participating in the experience.
   * [[float]] **transition** – Duration in seconds over which to transition to the new environment.
   * [[string]] **environment** – Name of an environmental setting in inventory, or its asset UUID (or empty string/NULL_KEY to clear).

| Value | Constant | Description |
| :--- | :--- | :--- |
| ENV_OK | 1 | The agent has been instructed to change their environment. |
| ENV_NOT_EXPERIENCE | -1 | The script is not running as part of an experience with a valid experience key. |
| ENV_NO_EXPERIENCE_PERMISSION | -2 | The agent has not granted permission. |
| ENV_NO_ENVIRONMENT | -3 | The environment inventory object could not be found. |
| ENV_INVALID_AGENT | -4 | Unable to find specified agent. |
| ENV_NO_EXPERIENCE_LAND | -7 | The experience has not been enabled or can not run on the land. |
| ENV_THROTTLE | -8 | The scripts have exceeded the throttle.  Wait and retry the request. |

## Caveats
   * This function requires an [[Experience|Experience-Tools]].
* The agent's viewer may choose to ignore this command.
* An environment set locally on the viewer will override any environment set from this function.
* If a UUID is passed as the environment parameter and that UUID does not specify an environment setting, the viewer quietly ignores the instruction.
* The ENV_OK constant is only present on Lua-enabled sims. On older sims, use it's value of 1 instead

## Examples
### Example 1
```LSL
string gEnvironment = "A-12AM"; // Can be asset's name in object's inventory or the asset ID
float gTransitionTime = 3.0;

default
{
    touch_start(integer total_number)
    {
        key person = llDetectedKey(0);
        if (llGetAgentSize(person) != ZERO_VECTOR)
        {
            llRequestExperiencePermissions(person, "");
        }
        else
        {
            llInstantMessage(person, "You need to be in the same region to change environment");
        }
    }

    experience_permissions(key agent_id)
    {
        integer envTest = llReplaceAgentEnvironment(agent_id, gTransitionTime, gEnvironment);
        if (envTest == 1)
        {
            llRegionSayTo(agent_id, 0, "Applying environment for " + (string)agent_id);
        }
        else
        {
            llRegionSayTo(agent_id, 0, "Cannot apply environment for " + (string)agent_id + " due to reason id: " + (string)envTest);
        }
    }

    experience_permissions_denied(key agent_id, integer reason)
    {
        llRegionSayTo(agent_id, 0, "Denied experience permissions for " + (string)agent_id + " due to reason id: " + (string)reason);
    }
}
```

## See Also
### Functions
* [[llGetEnvironment]]
   * [[llSetAgentEnvironment]]
   * [[llSetEnvironment]]
   * [[llReplaceEnvironment]]
