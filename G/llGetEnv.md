# [Function](functions): [[string]] llGetEnv( [[string]] name );
Returns a string containing the requested regional data specified by name.

   * [[string]] **name** – Name of the regional data to request (unrecognized strings return an empty string).

Note that the value returned is a string, you may need to cast it to an integer for use in calculations.

* "agent_limit"
   * Get the maximum number of avatars normally allowed on this region (teleport home, and login to last location, are allowed to exceed this).
   * *| Type to typecast to:* Yes
* "agent_limit_max"
   * Get the maximum configurable setting for number of agents in the region.
   * *| Type to typecast to:* Yes
* "agent_reserved"
   * Get the number of agent slots reserved for premium members in the region.
   * *| Type to typecast to:* Yes
* "agent_unreserved"
   * Get the number of unreserved (non-premium) agent slots configured for the region.
   * *| Type to typecast to:* Yes
* "dynamic_pathfinding"
   * Get the region's effective dynamic_pathfinding status, "enabled" or "disabled". This option is configured in the [Region Debug Console](https://wiki.secondlife.com/wiki/SimConsole)
   * *| Type to typecast to:* No
* "estate_id"
   * Numerical index identifying which estate a region belongs to. Main grid mainland is "1"
   * *| Type to typecast to:* Yes
* "estate_name"
   * "mainland", "Linden Homes", "My Happy Estate", etc.
   * *| Type to typecast to:* No
* "frame_number"
   * Get the frame number of the simulator, for example "42042".
   * *| Type to typecast to:* Yes
* "region_cpu_ratio"
   * Get number of regions per CPU for this region type. Returns "1" or "4".
   * *| Type to typecast to:* Yes
* "region_idle"
   * Get the region's [idle](http://community.secondlife.com/t5/Second-Life-Server/Region-Idling-FAQ/m-p/1535497) status, "1" or "0".
   * *| Type to typecast to:* Yes
* "region_product_name"
   * Get the type of region this is: "Estate / Full Region", "Mainland / Homestead", "Estate / Openspace", "Estate / Full Region - Skill Gaming" etc.
   * *| Type to typecast to:* No
* "region_product_sku"
   * Get the region's product number (as string).
   * *| Type to typecast to:* No
* "region_start_time"
   * Get the time the region was last (re)started, in [[llGetUnixTime]] format
   * *| Type to typecast to:* Yes
* "sim_channel"
   * Get the region's [channel](https://wiki.secondlife.com/wiki/Het-Grid_FAQ#What_is_a_channel.3F) string, for example "Second Life Server".
   * *| Type to typecast to:* No
* "sim_version"
   * Get the region's [version number](https://wiki.secondlife.com/wiki/Version_numbering#Second_Life_Server_Versioning) string, for example "10.11.30.215699".
   * *| Type to typecast to:* No
* "simulator_hostname"
   * Get the simhost running this region. Same as [[llGetSimulatorHostname]] but without the script delay.
   * *| Type to typecast to:* No
* "region_max_prims"
   * Get the maximum number of prims allowed on this region.
   * *| Type to typecast to:* Yes
* "region_object_bonus"
   * Get the region's object bonus factor.
   * *| Type to typecast to:* Yes
* "whisper_range"
   * Get the range for whispered chat in the region.
   * *| Type to typecast to:* Yes
* "chat_range"
   * Get the range for spoken chat in the region.
   * *| Type to typecast to:* Yes
* "shout_range"
   * Get the range for shouted chat in the region.
   * *| Type to typecast to:* Yes
* "region_rating"
   * Get the maturity rating of the region.  Same as [DATA_SIM_RATING](https://wiki.secondlife.com/wiki/DATA_SIM_RATING) from [[llRequestSimulatorData]].
   * *| Type to typecast to:* No
* "grid"
   * Get the [grid](https://wiki.secondlife.com/wiki/Land#Grid) the region is running on.
   * *| Type to typecast to:* No
* "allow_damage_adjust"
   * Are scripts allowed to adjust damage. Allowed by default.
   * *| Type to typecast to:* Yes
* "restrict_combat_log"
   * Whether scripts are restricted from writing into the combat log. Allowed by default.
   * *| Type to typecast to:* Yes
* "restore_health"
   * Is health reset to 100% on death. On by default.
   * *| Type to typecast to:* Yes
* "invulnerability_time"
   * invulnerability time applied after avatar death. 0.0 by default.
   * *| Type to typecast to:* Yes
* "damage_throttle"
   * The maximum number of points of damage a single source may inflict on a target per second. 0.0s by default.
   * *| Type to typecast to:* Yes
* "health_regen_rate"
   * The speed of health regeneration in hitpoints per second. 1/6s by default.
   * *| Type to typecast to:* Yes
* "death_action"
   * Set the action to take when an avatar dies in the region. Teleport home by default.
      * 0 = Teleport home
      * 1 = Teleport to parcel landing point.
      * 2 = Teleport to region telehub.
      * 3 = No action
   * *| Type to typecast to:* Yes
* "damage_limit"
   * The maximum number of points of damage that may be delivered by a single bullet or a single call to llDamage. If 0, there is no limit.
   * *| Type to typecast to:* Yes

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        string version = llGetEnv("sim_version");
        llOwnerSay("Region " + llGetRegionName() + " is running "
                   + llGetEnv("sim_channel") + " version " + version );

        list ver = llParseString2List(version, ["."], []);

        llOwnerSay("Build: "+llList2String(ver, 3));
        llOwnerSay("Build Date: "+llList2String(ver, 2)+"-"+llList2String(ver, 1)+"-20"+llList2String(ver, 0));
    }
}
```

## Notes
* Region idling lowers a region's framerate when no avatars are currently on or looking into the region.  Scripts measuring time dilation with [[llGetRegionTimeDilation]] may report significant time dilation if the region is idle.

## See Also
### Functions
* [[llRequestSimulatorData]]
   * [[llGetSimulatorHostname]]
   * [[llGetRegionFlags]]
