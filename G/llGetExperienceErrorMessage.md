# [Function](functions): [[string]] llGetExperienceErrorMessage( [[integer]] error );
![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png)
Returns a text description of the specified experience error code, or a description of XP_ERROR_UNKNOWN_ERROR if the error is invalid.

   * [[integer]] **error** – XP_ERROR_* error code constant to translate.

## Caveats
   * This function requires an [[Experience|Experience-Tools]].

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llOwnerSay(llGetExperienceErrorMessage(XP_ERROR_NONE));
    } 
}
```

## See Also
### Functions
* [[llCreateKeyValue]]
* [[llReadKeyValue]]
* [[llUpdateKeyValue]]
* [[llDeleteKeyValue]]
* [[llDataSizeKeyValue]]
* [[llKeyCountKeyValue]]
* [[llKeysKeyValue]]
### Events
* [experience permissions_denied](https://wiki.secondlife.com/wiki/experience_permissions_denied)
