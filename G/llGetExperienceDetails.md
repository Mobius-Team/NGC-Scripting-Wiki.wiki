# [Function](functions): [[list]] llGetExperienceDetails( [[key]] experience_id );
![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png)
Returns a list of details for the specified experience_id, formatted as [string experience_name, key owner_id, key experience_id, integer state, string state_message, key group_id].

   * [[key]] **experience_id** – UUID of the experience to query (can be NULL_KEY to retrieve details for the script's own experience).

If **experience_id** is [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY), then information about the script's experience is returned. In this situation, if the script isn't associated with an experience, an empty list is returned.

## Caveats
   * This function requires an [[Experience|Experience-Tools]].

## Examples
### Example 1
```LSL
default
   {
       touch_start(integer total_number)
       {
           key xp = "9170c22b-f445-ea5d-89fa-0f2f1e144f04";
           llOwnerSay(llDumpList2String(llGetExperienceDetails(xp), "\n"));
           // Prints:
           // Linden Realms
           // id
           // status msg
           
           llOwnerSay(llDumpList2String(llGetExperienceDetails(NULL_KEY), "\n"));
           // Print nothing if not associated with an XP or info about the associated experience
       }
   }
```

## See Also
### Functions
* [[llAgentInExperience]]
