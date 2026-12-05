# [Constant](constants): [[integer]] TRUE = 1;
Mnemonic constant representing a boolean TRUE value (integer 1). Used in conditional structures or variables to improve script readability.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `1` |

## Examples
### Example 1
```LSL
integer q;

default
{
    state_entry()
    {
        q = TRUE;
        if(q)
        {
            llSay(0, "TRUE");
            q = FALSE;
            if(!q)
            {
                llSay(0, "FALSE");
                q = TRUE;
                if(!q)
                {
                    llSay(0, "Won't say this");
                }
                else
                {
                    llSay(0, "TRUE");
                    q = FALSE;
                    if(q)
                    {
                        llSay(0, "Won't say this");
                    }
                    else
                    {
                        llSay(0, "FALSE");
                    }
                }
            }
            else
            {
                llSay(0, "Won't say this");
            }
        }
        else
        {
            llSay(0, "Won't say this");
        }
    }
}
```

## Notes
* Note that all non-zero integers test as 'true' in statements such as "if (x) ... "  but only the value 1 corresponds to TRUE as in "if (x == TRUE) ..."
* A double exclamation mark can be used to convert any 'true' or FALSE integer to Boolean TRUE/FALSE  as in "integer Bool = !!value;"

## See Also
### Articles
* [boolean](https://wiki.secondlife.com/wiki/boolean)
