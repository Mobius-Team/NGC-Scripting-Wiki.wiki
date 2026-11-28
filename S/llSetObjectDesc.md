# [Function](functions): llSetObjectDesc( [[string]] description );
Sets the description of the prim containing the script to description (limited to 127 characters).

   * [[string]] **description** – New description string (up to 127 characters).

## Caveats
* Changing the object description does not trigger a [changed](https://wiki.secondlife.com/wiki/changed) event.

## Examples
**Set this prim's description**

```LSL
default
{
    state_entry()
    {
        llSetObjectDesc("NEW PRIM DESCRIPTION");
    }
}
```

**Set the root prim's description**

```LSL
default
{
    state_entry()
    {
        llSetLinkPrimitiveParamsFast(LINK_ROOT,
            [PRIM_DESC, "NEW ROOT PRIM DESCRIPTION"]);
    }
}
```

## Notes
* Object descriptions are often used to store data that needs to be protected from script resets (see, for example, [Prim Attribute Overloading](https://wiki.secondlife.com/wiki/Prim_Attribute_Overloading)). However, descriptions are not immutable and can be tampered with by users or other scripts, either intentionally or accidentally, so this method should only be considered a last resort for data storage.
   * [[llLinksetDataWrite]] and associated functions are generally better suited for this purpose, because they allow for significantly more data storage and are much more secure against tampering.

## See Also
### Functions
* [[llGetObjectDesc]] – Gets the prim description.
   * [[llGetObjectName]] – Gets the prim name.
   * [[llSetObjectName]] – Sets the prim name.
