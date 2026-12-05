# [Constant](constants): [[string]] JSON_INVALID = \u{FDD0};
Indicates an invalid state or parameter. Returned by [[llList2Json]] when inputs are not well-formed, by [[llJsonValueType]] for an invalid JSON type, or by [[llJsonGetValue]] when attempting to access a nonexistent location.

|  |  |
| :---: | :---- |
| Type | [[string]] |
| Value | `"\u{FDD0}"` |
| Used with | [[llJsonGetValue]], [[llJsonValueType]], [[llList2Json]] |

## Caveats
* Do **not** use JSON_INVALID with the [[llList2Json]] or [[llJsonSetValue]] functions. Otherwise noncompliant, invalid Json text will result.

## Examples
### Example 1
```LSL
// Using JSON_INVALID to iterate over a json array
// of unknown length
string jsonText = "[1,2,3,5,6]";

default
{
    touch_start(integer total_number)
    {
        string item;
        integer iter;
        while ((item = llJsonGetValue(jsonText,[iter++])) != JSON_INVALID)
        {
            llOwnerSay(item); // "1","2","3","5","6"
        }
    }
}
```

## See Also
### Functions
* [[llList2Json]]
* [[llJsonValueType]]
