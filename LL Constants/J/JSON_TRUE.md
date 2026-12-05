# [Constant](constants): [[string]] JSON_TRUE = \u{FDD6};
Return value for [[llJsonValueType]] indicating that the value at the specified address in a JSON string is a boolean [[TRUE]].

|  |  |
| :---: | :---- |
| Type | [[string]] |
| Value | `"\u{FDD6}"` |
| Used with | [[llJsonValueType]] |

## Examples
### Example 1
```LSL
//  showing difference between JSON_TRUE & JSON_FALSE
//  and their LSL equivalents within a JSON text string
 
run_json_test(string input)
{
//  [true,false]
    say(input);
 
//  unicode equivalent of JSON_FALSE
    say(llJsonGetValue(input, [1]));
 
    input = llList2Json(JSON_ARRAY, [TRUE, FALSE]);
 
//  [1,0]
    say(input);
 
//  0
    say(llJsonGetValue(input, [1]));
}
 
say(string message)
{
    llOwnerSay(message);
//  llRegionSayTo(llGetOwner(), PUBLIC_CHANNEL, message);
//  llWhisper(PUBLIC_CHANNEL, message);
}
 
default
{
    touch_end(integer num_detected)
    {
        string TEST_STRING_JSON = llList2Json(JSON_ARRAY, [
                                              JSON_TRUE, JSON_FALSE]);
 
//      copy 'TEST_STRING_JSON' from the following function call
//      to the string 'input' in the function declaration
//      and run a test on 'input' to not (!) modify 'TEST_STRING_JSON'
//      but its copy instead
 
        run_json_test(TEST_STRING_JSON);
    }
}
```

## See Also
### Functions
* [[llJsonValueType]]
