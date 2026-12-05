# [Constant](constants): [[integer]] PRIM_TEXT = 26;
Prim parameter [PRIM_TEXT, string text, vector color, float alpha] to get or set the object's floating/hover text (equivalent to [[llSetText]]).

`[ PRIM_TEXT, string text, vector color, float alpha ]`

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `26` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        // a string to display
        string displayMessage = llGetDisplayName( llGetOwner() ) + ", test number "; 
        
        // just so could test changing the displayMessage
        integer loopControl;
        for( loopControl = 1; loopControl < 3; ++loopControl )
        {
            // on first iteration set the text 
            if( loopControl == 1 )
            {
                llSetPrimitiveParams([PRIM_TEXT, displayMessage + (string)loopControl + ".", <1, 0, 0>, 1.0]);
            }
            
            // on second iteration get the text and say it. 
            else if( loopControl == 2 )
            {
                llSay(0, llDumpList2String(llGetPrimitiveParams([PRIM_TEXT]), " "));
            }
        }
    }
}
```

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llSetLinkPrimitiveParamsFast]]
* [[llGetPrimitiveParams]]
* [[llGetLinkPrimitiveParams]]
* [[llSetText]]
