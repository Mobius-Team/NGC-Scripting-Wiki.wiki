# [Constant](constants): [[string]] NULL_KEY = 00000000-0000-0000-0000-000000000000;
A special string constant used as a null or empty key value.

|  |  |
| :---: | :---- |
| Type | [[string]] |
| Value | `"00000000-0000-0000-0000-000000000000"` |

## Examples
### Example 1
```LSL
// Returns 2 for valid keys, 1 for NULL_KEY, 0 for invalid keys.
integer isKey(key input)
{
    if (input) return 2;
    return (input == NULL_KEY);
}
```
### Example 2
```LSL
default
{
    state_entry()
    {
        // NULL_KEY itself is evaluated as FALSE only when typecast to key.
        if (NULL_KEY) { llOwnerSay("NULL_KEY is TRUE");  } // Correct.
        else          { llOwnerSay("NULL_KEY is FALSE"); } // Never.

        if ((key) NULL_KEY) { llOwnerSay("Casted NULL_KEY is TRUE");  } // Never.
        else                { llOwnerSay("Casted NULL_KEY is FALSE"); } // Correct.

        // NULL_KEY won't match keys in lists without typecasting.
        // The following list contains a null key because avatars don't have creators:
        list details = llGetObjectDetails(llGetOwner(), [OBJECT_CREATOR]);
        integer index = llListFindList(details, [NULL_KEY]);
        if (index >= 0) { llOwnerSay("NULL_KEY was found in list"); } // Never.
        else             { llOwnerSay("NULL_KEY was NOT found in list"); } // Correct.
    }
}
```

## Notes
In most situations NULL_KEY isn't needed; an empty string ("") will suffice. To take advantage of this certain practices have to be avoided. In many applications keys are checked against NULL_KEY to determine if they are valid; this is bad practice.

LSL makes it easy to check if a key is valid. Simply use the key as the parameter for a conditional.

That is, instead of `if(uuid != NULL_KEY)`, use `if(uuid)`. `if(uuid)` will only return [[TRUE]] if it is a valid key that is also not a null key.

## See Also
### Functions
* [[llAvatarOnSitTarget]]
* [[llDetectedKey]]
* [[llGetNotecardLine]]
* [[llGetLandOwnerAt]]
* [[llGetPermissionsKey]]
* [[llGetTexture]]
* [[llListen]]
### Events
* [[attach]]
