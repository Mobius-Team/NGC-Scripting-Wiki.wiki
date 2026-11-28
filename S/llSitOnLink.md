# [Function](functions): [[integer]] llSitOnLink( [[key]] agent_id, [[integer]] link );
![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png)
Forces the avatar specified by agent_id (who must be participating in the experience) to sit on the sit target of the prim indicated by link. If occupied, searches down the linkset for an available sit target. Returns an integer.

   * [[key]] **agent_id** – UUID of the avatar being forced to sit.
   * [[integer]] **link** – Link number for the prim containing the desired sit target.

If successful, this method returns SIT_OK.  

If the function fails, it returns a negative number constant.

Link constants that indicate a single prim may be used for the link parameter.  These are LINK_ROOT and LINK_THIS.  Other constants such as LINK_SET, LINK_CHILDREN, LINK_ALL_OTHERS will return an INVALID_LINK error.

***This method must be called from an experience enabled script running on land that has enabled the experience key.***  If these conditions are not met this method returns a NOT_EXPERIENCE error.

The targeted avatar must also have accepted the experience.  If the user is not participating in the experience this method returns NO_EXPERIENCE_PERMISSION. If the avatar id can not be found or is not over land that has enabled the experience this method returns INVALID_AGENT.

If there are no valid sit targets remaining in the linkset this method returns NO_SIT_TARGET and no action is taken with the avatar.

If the avatar does not have access to the parcel containing the prim running this script, this call fails.

## Caveats
   * This function requires an [[Experience|Experience-Tools]].
* The SIT_OK constant is only present on Lua-enabled sims. On older sims, use it's value of 1 instead

## Examples
### Example 1
```LSL
integer gLinkId = LINK_THIS;

default
{
    touch_start(integer total_number)
    {
        llRequestExperiencePermissions(llDetectedKey(0), "");
    }

    experience_permissions(key agent_id)
    {
        integer sitTest = llSitOnLink(agent_id, gLinkId);
        if (sitTest != 1)
        {
            llInstantMessage(agent_id, "Cannot force agent " + (string)agent_id + " to sit due to reason id: " + (string)sitTest);
        }
    }

    experience_permissions_denied(key agent_id, integer reason)
    {
        llInstantMessage(agent_id, "Denied experience permissions for " + (string)agent_id + " due to reason id: " + (string)reason);
    }
}
```

## Notes
This function was introduced in conjunction with new [[primitive parameter|llSetPrimitiveParams]] constants: [PRIM_ALLOW_UNSIT](https://wiki.secondlife.com/wiki/PRIM_ALLOW_UNSIT), [PRIM_SCRIPTED_SITS_ONLY](https://wiki.secondlife.com/wiki/PRIM_SCRIPTED_SITS_ONLY), and [PRIM_SIT_TARGET](https://wiki.secondlife.com/wiki/PRIM_SIT_TARGET).

## See Also
### Functions
* [[llLinkSitTarget]]
* [[llSitTarget]]
* [[llSetSitText]]
* [[llAvatarOnLinkSitTarget]]
* [[llAvatarOnSitTarget]]
* [[llUnSit]]

### Constants

* [PRIM_ALLOW_UNSIT](https://wiki.secondlife.com/wiki/PRIM_ALLOW_UNSIT)
* [PRIM_SCRIPTED_SIT_ONLY](https://wiki.secondlife.com/wiki/PRIM_SCRIPTED_SIT_ONLY)
* [PRIM_SIT_TARGET](https://wiki.secondlife.com/wiki/PRIM_SIT_TARGET)
