# [Function](functions): void llAddToLandBanList( key avatar, float hours );

Adds the avatar to the parcel ban list for the specified number of hours. A value of 0 hours adds the avatar indefinitely. Banned users teleporting to the parcel are redirected to a neighboring parcel; the minimum accepted duration is 0.01 hours (approximately 36 seconds).

## Parameters

| Type | Name | Description |
| --- | --- | --- |
| `key` | `avatar` | UUID of the avatar to add to the ban list. |
| `float` | `hours` | Duration, in hours, to ban the avatar for (0 for indefinite). |

## Caveats
* This function causes the script to sleep for 0.1 seconds.
* Must be owned by the land owner.
* When values below 1 are used, it seems the function bans in approximately 30 second increments. (Probably 36 second increments, as 0.01 of an hour is 36 seconds)

## Examples
```LSL
// This is not a complete solution, requires full avatar names to work - even for unbanning someone!
// This is meant only as an example of the land ban and pass management functions.
// free to copy, use, modify, distribute - just don't ask me to debug your modified code. ;-)
// 
// Commands are:
//   /5 ban:full_avatar_name
//   /5 tempban:full_avatar_name
//   /5 unban:full_avatar_name
//   /5 pass:full_avatar_name
//   /5 unpass:full_avatar_name
//   /5 clearban
//   /5 clearpass

string command;

default
{
    state_entry()
    {
        llListen(5, "", llGetOwner(), "");
    }
    
    on_rez(integer param)
    {
        llResetScript();
    }

    listen(integer chan, string name, key id, string message)
    {
        if (command != "")
        {
            llOwnerSay("Sorry, still processing last command, try again in a second.");
        }
        
        list args = llParseString2List(message,[":"],[]);
        command = llToLower(llList2String(args,0));
        
        if (command == "clearbans")
        {
            llResetLandBanList();
        }
        if (command == "clearpass")
        {
            llResetLandPassList();
        }
        else
        {
            llSensor(llList2String(args,1),NULL_KEY,AGENT,96,PI);
        }
    }
    
    no_sensor()
    {
        command = "";
    }
    
    sensor(integer num)
    {
        integer i = 0;
        for (; i < num; ++i)
        {
            if (command == "ban")
            {
                // Ban indefinetely 
                llAddToLandBanList(llDetectedKey(i),0.0);
            }
            if (command == "tempban")
            {
                // Ban for 1 hour.
                llAddToLandBanList(llDetectedKey(i),1.0);
            }
            if (command == "unban")
            {
                llRemoveFromLandBanList(llDetectedKey(i));
            }
            if (command == "pass")
            {
                // Add to land pass list for 1 hour
                llAddToLandPassList(llDetectedKey(i),1.0);
            }
            if (command == "unpass")
            {
                llRemoveFromLandPassList(llDetectedKey(i));
            }
        }
        command = "";
    }
}
```

## See Also
### Functions
* [[llAddToLandPassList]]
* [[llRemoveFromLandBanList]]
* [[llRemoveFromLandPassList]]
* [[llResetLandBanList]]
* [[llResetLandPassList]]

## Source

* [Second Life Wiki: LlAddToLandBanList](https://wiki.secondlife.com/wiki/LlAddToLandBanList)
* [Linden Lab canonical LSL definitions](https://github.com/secondlife/lsl-definitions)

## Attribution

Second Life Wiki-derived material is adapted from the [Second Life Wiki](https://wiki.secondlife.com/) and is available under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) unless otherwise noted. Canonical signature/type/value metadata is sourced from Linden Lab's `lsl-definitions` repository.