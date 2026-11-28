# [Function](functions): [[string]] llGetScriptName();
Returns a string containing the name of the script calling this function.

## Examples
### Example 1
Remove the current script from the object

```LSL
default
{
    state_entry()
    {
        llRemoveInventory(llGetScriptName());
    }
}
```
