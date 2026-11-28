# [Function](functions): [[integer]] llGetAgentInfo( [[key]] id );
Returns an integer bitfield containing status information about the agent specified by id (such as AGENT_FLYING, AGENT_ATTACHMENTS, AGENT_SITTING, etc.).

   * [[key]] **id** – UUID of the avatar in the same region.

## Caveats
* [AGENT_BUSY](https://wiki.secondlife.com/wiki/AGENT_BUSY) indicates that the "busy" [internal animation](https://wiki.secondlife.com/wiki/Internal_Animations) is playing, even if the user is not truly in busy mode.
* **On server 1.40 and below**, [AGENT_TYPING](https://wiki.secondlife.com/wiki/AGENT_TYPING) indicated that the "type" internal animation is playing, it would not be set if the user disabled [PlayTypingAnim](https://wiki.secondlife.com/wiki/Debug_Settings). **On server 1.42 and up**, it reflects [typing start/stop messages](https://wiki.secondlife.com/wiki/ChatFromViewer) from the client and does not depend on the  animation. If the old behavior is desired, use [[llGetAnimationList]] and look for  — SVC-787
* `[AGENT_ALWAYS_RUN](https://wiki.secondlife.com/wiki/AGENT_ALWAYS_RUN) | [AGENT_WALKING](https://wiki.secondlife.com/wiki/AGENT_WALKING)` indicates that the user requested to run using standard viewer controls. Use [[llGetAnimation]] to also detect running caused by physics.
* This function does not return reliable information immediately after a border crossing. Use [[llGetAnimation]] instead, if you can. — SVC-3177
* [AGENT_AUTOMATED](https://wiki.secondlife.com/wiki/AGENT_AUTOMATED) may unexpectedly be enabled, see [its caveats](https://wiki.secondlife.com/wiki/AGENT_AUTOMATED) for more detail.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer buf)
    {
        buf = llGetAgentInfo(llDetectedKey(0));
        string out;
        if(buf & AGENT_FLYING)
            out += "The agent is flying.\n";
        else
            out += "The agent is not flying.\n";
 
        if(buf & AGENT_ATTACHMENTS)
        {
            if(buf & AGENT_SCRIPTED)
                out += "The agent has scripted attachments.\n";
            else
                out += "The agent's attachments are unscripted.\n";
        }
        else
            out += "The agent does not have attachments.\n";
 
        if(buf & AGENT_MOUSELOOK)
            out += "the agent is in mouselook.";
        else
            out += "the agent is in normal camera mode.";
        llWhisper(0, out);
    }
}
```

## Notes
This is not a good way of testing if an avatar is in the region, use [[llGetAgentSize]] instead.

## See Also
### Functions
* [[llRequestAgentData]]
   * [[llGetAnimation]]
   * [[llGetAnimationList]]
