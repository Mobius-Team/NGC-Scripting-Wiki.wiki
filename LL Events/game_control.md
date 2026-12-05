# [Event](events): game_control( [[key]] id, [[integer]] button_levels, [[list]] axes ){ ; }
![Unimplemented](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Unimplemented.png)
Triggered when a compatible viewer sends game controller input changes for the avatar specified by id. Only triggers for scripts in attachments or seats.

* [[key]] **id** – UUID of the avatar supplying controller input.
* [[integer]] **button_levels** – A 32-bit mask representing the canonical buttons currently held down on the controller.
* [[list]] **axes** – A list of six float values in the range [-1.0, 1.0] representing canonical controller axes.

## Caveats
* This event is not supported by NGC / OpenSimulator (YEngine).
* If enabled at the client: avatar movements may be translated into GameControl input.
* There is room for 32 buttons [bits 0 through 31] however at most only 16 buttons can be simultaneously held down at any one time.
* There are currently always 6 **axes** values, even when the controller device has more or less
   * **DO NOT** read the axes list from the end, use negative indexes to access it, or assume it's length, the list may gain new axes over time
   * All **axes** elements will be in range [-1,1]
   * By default, 
      * Left-tilting a thumbstick on **GAME_CONTROL_AXIS_LEFTX** or **GAME_CONTROL_AXIS_RIGHTX** yields a positive value, while right-tilting yields a negative value
      * Up-tilting a thumbstick on **GAME_CONTROL_AXIS_LEFTY** or **GAME_CONTROL_AXIS_RIGHTY** yields a positive value, while down-tilting yields a negative value
      * Pulling a trigger will increase the value of **GAME_CONTROL_AXIS_TRIGGERLEFT** or **GAME_CONTROL_AXIS_TRIGGERRIGHT**, while releasing will decrease the value

## Examples
### Example 1
```LSL
integer prev_button_levels = 0;
integer print_list(string name, integer type, list data)
{
    integer data_length = llGetListLength(data);
    string text = name + " : ";
    if (data_length > 0)
    {
        integer use_comma = FALSE;
        integer i = 0;
        for (i = 0; i < data_length; i++)
        {
            if (!use_comma)
            {
                use_comma = TRUE;
            }
            else
            {
                text += ",";
            }
            if (type == TYPE_INTEGER)
            {
                integer b = (llList2Integer(data, i));
                text += (string)(b);
                llOwnerSay("pack i=" + (string)(i) + " b=" + (string)(b));
            }
            else if (type == TYPE_FLOAT)
            {
                text += (string)(llList2Float(data, i));
            }
        }
    }
    llOwnerSay(text); 
    return data_length;
}

string bits2nybbles(integer bits)
{
    integer lsn; // least significant nybble
    string nybbles = "";
    do
        nybbles = llGetSubString("0123456789ABCDEF", lsn = (bits & 0xF), lsn) + nybbles;
    while (bits = (0xfffFFFF & (bits >> 4)));
    return nybbles;
}

default
{
    state_entry()
    {
        key agent = llGetOwner();
        llRequestPermissions(agent, PERMISSION_GAME_CONTROL);
        llRegionSayTo(agent, 0, "Accept the permissions request to proceed.");
    }
    
    run_time_permissions(integer perm)
    {
        if(perm & PERMISSION_GAME_CONTROL)
        {
            llOwnerSay("Received PERMISSION_GAME_CONTROL from " 
                + llKey2Name(llGetPermissionsKey())
                + ".  Ready for game_control events");
        }
    }

    game_control(key id, integer button_levels, list axes)
    {
        integer button_edges = button_levels ^ prev_button_levels;
        prev_button_levels = button_levels;

        string button_levels_hex = bits2nybbles(button_levels);
        string button_edges_hex = bits2nybbles(button_edges);
        llOwnerSay("game_control :");
        llOwnerSay("  button_levels=0x" + button_levels_hex);
        llOwnerSay("  button_edges=0x" + button_edges_hex);
        print_list("  axes", TYPE_FLOAT, axes);
    }
}
```

## See Also
### Functions
* llGetGameControlMode
* llGetGameControlModeAxes
* llGetGameControlModeButtons
* [[llRequestPermissions]]
### Events
* [[control]]
### Articles
[LSL Game Control Beta](https://wiki.secondlife.com/wiki/LSL_Game_Control_Beta)
