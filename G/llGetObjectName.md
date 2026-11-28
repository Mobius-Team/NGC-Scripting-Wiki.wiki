# [Function](functions): [[string]] llGetObjectName();
Returns a string containing the name of the specific prim containing the script.

This function **does not** get the name of the object's rootprim, but the name of the prim containing the script. Please use [[llGetLinkName]]([LINK_ROOT](https://wiki.secondlife.com/wiki/LINK_ROOT)); instead.

## Caveats
* The prim name is limited to 63 bytes, any string longer than that will be truncated. This truncation does not always happen when the attribute is set or read.
* This function may return "(Waiting)" sometimes. See: [#Notes](https://wiki.secondlife.com/wiki/#Notes)

## Examples
**Get this prim's name**

```LSL
default
{
    state_entry()
    {
    //  PUBLIC_CHANNEL has the integer value 0
        llSay(PUBLIC_CHANNEL, "This prim's name: " + llGetObjectName() );
    }
}
```

**Get the root prim's name**

```LSL
default
{
    state_entry()
    {
    //  PUBLIC_CHANNEL has the integer value 0
        llSay(PUBLIC_CHANNEL, "Root prim's name: "
            + llGetLinkName(LINK_ROOT));
    }
}
```

## Notes
### Erroneous "(Waiting)"

Presumably the function queries the asset server for a predetermined time and returns "(Waiting)" if that elapses.
It then silently proceeds to the next instruction.
A work around therefore, might be to test object name is not "(Waiting)" after calling llGetObjectName.

## See Also
### Functions
* [[llSetObjectName]] – Set the prims name
   * [[llGetLinkName]] – Get a linked prims name
   * [[llGetObjectDesc]] – Get the prims description
   * [[llSetObjectDesc]] – Sets the prims description
   * [[llGetObjectDetails]]
### Articles
* [Prim Attribute Overloading](https://wiki.secondlife.com/wiki/Prim_Attribute_Overloading)
