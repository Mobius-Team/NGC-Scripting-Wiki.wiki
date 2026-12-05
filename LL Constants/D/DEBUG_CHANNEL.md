# [Constant](constants): [[integer]] DEBUG_CHANNEL = 2147483647;
A chat channel reserved for script debugging and error messages. Passing this to [[llSay]], [[llWhisper]], or [[llShout]] prints text to the Script Warning/Error Window and broadcasts it to nearby avatars' script consoles.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `2147483647` |
| NGC value | `0x7FFFFFFF` (differs from Second Life) |
| Used with | [[listen]], [[llListen]], [[llRegionSay]], [[llSay]], [[llShout]], [[llTextBox]], [[llWhisper]] |

## Notes
```LSL
key owner;

default{//little link_message debugging script
    link_message(integer a, integer b, string c, key d){
        llSay(DEBUG_CHANNEL, llList2CSV([a,b,c,d]));
        if(llGetOwner() != owner)
            llSetScriptState(llGetScriptName(), FALSE);
    }
    state_entry(){
        owner = llGetOwner();
    }
}
```

## See Also
### Functions
* [[llWhisper]]
* [[llSay]]
* [[llShout]]
* [[llRegionSay]]
* [[llRegionSayTo]]
* [[llListen]]
### Events
* [[listen]]
