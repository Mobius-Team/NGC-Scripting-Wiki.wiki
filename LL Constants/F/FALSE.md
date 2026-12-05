# [Constant](constants): [[integer]] FALSE = 0;
Constant representing a boolean FALSE value. Used in conditional structures or variables to improve readability over the integer value (0).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0` |

## Examples
### Example 1
```LSL
integer is_owner(key inputKey)
{
    if (inputKey == llGetOwner() )
        return TRUE;
//  else
        return FALSE;
}

default
{
    touch_start(integer num_detected)
    {
        key id = llDetectedKey(0);

        if ( is_owner(id) )
            llSay(0, "Hello, you're my owner!");
        else
            llSay(0, "Hello, you're not my owner!");
    }
}
```
### Example 2
```LSL
default
{
    state_entry()
    {
        integer q = TRUE;
        if(q)
        {
            llSay(0, "TRUE");
            q = FALSE;
            if(!q)
            {
                llSay(0, "FALSE");
                q = TRUE;
                if(!q)
                    llSay(0, "Won't say this.");

                else
                {
                    llSay(0, "TRUE");
                    q = FALSE;
                    if(q)
                        llSay(0, "Won't say this.");

                    else
                        llSay(0, "FALSE");
                }
            }
            else
                llSay(0, "Won't say this.");
        }
        else
            llSay(0, "Won't say this.");
    }
}
```

## See Also
### Articles
* [boolean](https://wiki.secondlife.com/wiki/boolean)
