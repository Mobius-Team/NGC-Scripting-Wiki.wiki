# [Constant](constants): [[integer]] AGENT_AUTOMATED = 0x4000;
Used with [[llGetAgentInfo]] to identify if the avatar is registered with Linden Lab as an automated/scripted agent (bot).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x4000` (16384) |
| Used with | [[llGetAgentInfo]] |

## Caveats
In certain unusual circumstances, some old avatars, which have a "special" status due to some kind of promotional package available during a period of time, *might* have bit `0x4000` set by mistake — possibly because such a flag hadn't been documented before and was inadvertently reused in April 2023 to flag  automated agents. These perfectly regular *human* avatars are thus flagged as 'bots by LSL, as well as by the land management tools. This was reported as BUG-234283 and the solution seems to be to contact Linden Lab's support team.

## Examples
### Example 1
```LSL
// Simple bot detector.
// Place the script in a prim, Attach it as a HUD,
// touch to identify which avatars in the parcel are bots.
//
// 🅭 2023 by Gwyneth Llewelyn. Some rights reserved.
// Licensed under a MIT license (https://gwyneth-llewelyn.mit-license.org/)
//
// Based on the LSL Wiki example at https://wiki.secondlife.com/wiki/LlGetAgentList
//
default
{
    touch_start(integer total_number)
    {
        list avatarsInParcel = llGetAgentList(AGENT_LIST_PARCEL, []);
        integer numOfAvatars = llGetListLength(avatarsInParcel);

        // If no avatars are present in the parcel, abort avatar listing process and give a short notice.
        // Note that at least one avatar will be present, namely, the one running this script!
        if (numOfAvatars < 2)
        {
            llOwnerSay("Neither avatars nor 'bots found in the current parcel.");
            return;
        }
        integer numOfBots;  // counts #bots
        integer index;
        while (index < numOfAvatars)
        {
            key id = llList2Key(avatarsInParcel, index);
            string name = llKey2Name(id);

            if (llGetAgentInfo(id) & AGENT_AUTOMATED) {
                ++numOfBots;
                llOwnerSay((string)numOfBots + ": " + name + " [" + (string)id + "] ('bot)");
            }
            ++index;
        }
        if (numOfBots == 0) {
            llOwnerSay("No 'bots found in parcel,");
            if (numOfAvatars > 1) {
                llOwnerSay("only other humans (including yourself).");
            } else {
                llOwnerSay("you're the only human around.");
            }
        } else {
            llOwnerSay("--------\nTotal # of humans: " + (string)(numOfAvatars - numOfBots)+ " (counting yourself)\nTotal # of 'bots: " + (string)numOfBots);
        }
    }
}
```

## Notes
* Flag added on the SL Wiki by Rider Linden on 13 April 2023‎, following the Linden Lab announcement on their [new Scripted Agent Privacy Policy](https://wiki.secondlife.com/wiki/Linden_Lab_Official:Scripted_Agent_Policy).
* For those OpenSimulator fans out there: use [osIsNpc()](http://opensimulator.org/wiki/OsIsNpc) instead ('bots are handled *very* differently!).

## See Also
### Functions
* [[llGetAgentInfo]]
