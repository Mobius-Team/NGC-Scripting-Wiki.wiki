# [Constant](constants): [[string]] JSON_DELETE = \u{FDD8};
A constant used to delete a value within a JSON text string.

|  |  |
| :---: | :---- |
| Type | [[string]] |
| Value | `"\u{FDD8}"` |

## Caveats
* Using JSON_DELETE will **not** prune empty objects or arrays at higher levels.
* Using JSON_DELETE to delete a non-existent array or object element in a JSON string will return [[JSON_INVALID]], not an unaltered string.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num_detected)
    {
        string jsonString = "[1,2,3,4,5]";

        llSay(PUBLIC_CHANNEL, "Original: " + jsonString);

    //  we remove the first item (list has zero-based index!)
        jsonString = llJsonSetValue(jsonString, [0], JSON_DELETE);

    //  "[2,3,4,5]"
        llSay(PUBLIC_CHANNEL, "Modified: " + jsonString);
    }
}
```

## See Also
### Functions
* [[llJsonSetValue]]
