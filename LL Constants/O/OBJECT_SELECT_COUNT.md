# [Constant](constants): [[integer]] OBJECT_SELECT_COUNT = 37;
Flag used with [[llGetObjectDetails]] to get the total number of agents/avatars actively selecting any link in the object. Returns 0 if the target is an avatar.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `37` |
| Used with | [[llGetObjectDetails]] |

## Examples
### Example 1
```LSL
//If someone selects the object it will glow
default
{
    state_entry()
    {
        llSetTimerEvent(0.01);
    }
    
    timer()
    {
        list details = llGetObjectDetails(llGetKey(), [OBJECT_SELECT_COUNT]);
        integer objectSelectCount = llList2Integer(details, 0);
        if(objectSelectCount > 0)
        {
            llSetLinkPrimitiveParamsFast(LINK_SET,  [ PRIM_GLOW, ALL_SIDES, 0.1] );
        }else
        {
            
            llSetLinkPrimitiveParamsFast(LINK_SET,  [ PRIM_GLOW, ALL_SIDES, 0.0] );
        }
    }
}
```

## See Also
### Functions
* [[llGetObjectDetails]]
