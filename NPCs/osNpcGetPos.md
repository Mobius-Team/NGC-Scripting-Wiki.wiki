# [Function](functions): [[vector]] osNpcGetPos( [[key]] npc );
Return the current position of the NPC.

### See Also

* [[osNpcGetPos]]
* [[osNpcGetRot]]
* [[osNpcSetRot]]
* [[osNpcMoveTo]]
* [[osNpcMoveToTarget]]
* [[osNpcStopMoveToTarget]]

|  |  |
| :---: | :---- |
| Threat Level | High |
| Permissions | `${OSSL\|osslNPC}` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osNpcGetPos Script Exemple
// Author: djphil
//
 
key npc;
 
default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osNpcGetPos usage.");
    }
 
    touch_start(integer number)
    {
        key toucher = llDetectedKey(0);
        vector npcPos = llGetPos() + <1.0, 0.0, 1.0>;
        osAgentSaveAppearance(toucher, "appearance");
        npc = osNpcCreate("ImYour", "Clone", npcPos, "appearance");
        state hasNPC;
    }
}
 
state hasNPC
{
    state_entry()
    {
        llSetTimerEvent(5.0);
    }
 
    timer()
    {
        llSetTimerEvent(0.0);
        osNpcSay(npc, "Hello world!");
        osNpcSay(npc, "My current position is: " + (string)osNpcGetPos(npc));
    }
 
    touch_start(integer number)
    {
        osNpcSay(npc, "Goodbye!");
        llSetTimerEvent(0.0);
        osNpcRemove(npc);
        npc = NULL_KEY;
        state default;
    }
}
```

## Notes
This function was added in 0.7.2-post-fixes

## See Also
### Functions
   * [[osNpcGetRot]]
   * [[osNpcSetRot]]
   * [[osNpcMoveTo]]
   * [[osNpcMoveToTarget]]
   * [[osNpcStopMoveToTarget]]

---
