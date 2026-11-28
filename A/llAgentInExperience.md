# [Function](functions): [[integer]] llAgentInExperience( [[key]] agent );
![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png)
Returns TRUE if the specified agent is in the experience and the experience can run in the current region/location; returns FALSE otherwise.

   * [[key]] **agent** – UUID of the avatar in the same region to query.

## Caveats
   * This function requires an [[Experience|Experience-Tools]].
* Agent must be over a parcel that has the Experience allowed or FALSE is returned with Land Scope Experience compiled scripts.

## Examples
### Example 1
```LSL
default
{
  touch_start(integer total_number)
  {
    if(llAgentInExperience(llDetectedKey(0)))
    {
      llOwnerSay(llDetectedName(0)+ " is in my experience");
    }
    else
    {
      llOwnerSay(llDetectedName(0)+ " is not in my experience");
    }
  } 
}
```

## See Also
### Functions
* [[llGetExperienceDetails]]
