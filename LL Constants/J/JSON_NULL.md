# [Constant](constants): [[string]] JSON_NULL = \u{FDD5};
Return value for [[llJsonValueType]] indicating that the value at the specified address in a JSON string is a JSON null.

|  |  |
| :---: | :---- |
| Type | [[string]] |
| Value | `"\u{FDD5}"` |
| Used with | [[llJsonValueType]] |

## Examples
### Example 1
```LSL
// Showing usage of JSON_NULL
// within a Json text string
string jText;

default
{
    state_entry(){
        jText = llList2Json(JSON_OBJECT, ["A", 4, "B", 5]);
        llOwnerSay(jText); // jText is '{"A":4,"B":5}'
        llOwnerSay(llJsonGetValue(jText, ["B"])); // The string "5"
        jText = llJsonSetValue(jText, ["B"], JSON_NULL);
        llOwnerSay(jText); // jText is now '{"A":4,"B":null}'
        llOwnerSay(llJsonGetValue(jText, ["B"])); // The Unicode value of JSON_NULL

        }
}
```

## See Also
### Functions
* [[llJsonValueType]]
* [[llJsonGetValue]]
