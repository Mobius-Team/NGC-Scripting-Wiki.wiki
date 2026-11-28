# [Function](functions): [[string]] llGetObjectDesc();
Returns a string containing the description of the specific prim containing the script.

To get the *object's* description (not the current prim's), use [PRIM_DESC](https://wiki.secondlife.com/wiki/PRIM_DESC) or [OBJECT_DESC](https://wiki.secondlife.com/wiki/OBJECT_DESC).

## Caveats
This function **does not** get the description of the object's rootprim, but the description of the prim containing the script. Please use [[llList2String]]([[llGetLinkPrimitiveParams]]([LINK_ROOT](https://wiki.secondlife.com/wiki/LINK_ROOT), [ [PRIM_DESC](https://wiki.secondlife.com/wiki/PRIM_DESC) ]), 0); instead.

## Examples
| **Get this prim's description** |
| :--- |
| \|
```LSL
default
{
    state_entry()
    {
    //  PUBLIC_CHANNEL has the integer value 0
        llSay(PUBLIC_CHANNEL, "This prim's description: " + llGetObjectDesc() );
    }
}
```

**Get the root prim's description**

```LSL
default
{
    state_entry()
    {
    //  PUBLIC_CHANNEL has the integer value 0
        llSay(PUBLIC_CHANNEL, "Rootprim's description: "
            + llList2String(llGetLinkPrimitiveParams(LINK_ROOT, [ PRIM_DESC ]), 0));
    }
}
```

## See Also
### Functions
* [[llSetObjectDesc]] – Sets the prim description.
   * [[llGetObjectName]] – Gets the prim name.
   * [[llSetObjectName]] – Sets the prim name.
   * [[llGetObjectDetails]]
### Articles
* [Prim Attribute Overloading](https://wiki.secondlife.com/wiki/Prim_Attribute_Overloading)
