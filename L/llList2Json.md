# [Function](functions): [[string]] llList2Json( [[string]] type, [[list]] values );
Converts the list values into a JSON string of the specified type (either a JSON_ARRAY or a JSON_OBJECT). Returns JSON_INVALID if an error is encountered.

   * [[string]] **type** – JSON target type (JSON_ARRAY or JSON_OBJECT).
   * [[list]] **values** – List of values to serialize.

See [Json_usage_in_LSL](https://wiki.secondlife.com/wiki/Json_usage_in_LSL)
* If type is [JSON_OBJECT](https://wiki.secondlife.com/wiki/JSON_OBJECT) the list must be a strided list of key, value pairs and a string representing a json object will be returned.
* If type is [JSON_ARRAY](https://wiki.secondlife.com/wiki/JSON_ARRAY) then a string representing a json array will be returned.
* If type is any other string then [JSON_INVALID](https://wiki.secondlife.com/wiki/JSON_INVALID) will be returned.
* Json types from the input list are inferred from the LSL data type
   * [[integer]] and [[float]] types are encoded as [JSON_NUMBER](https://wiki.secondlife.com/wiki/JSON_NUMBER)
   * "true" and "false" are encoded as [JSON_TRUE](https://wiki.secondlife.com/wiki/JSON_TRUE) and [JSON_FALSE](https://wiki.secondlife.com/wiki/JSON_FALSE), respectively
   * "null" is encoded as [JSON_NULL](https://wiki.secondlife.com/wiki/JSON_NULL)
   * properly-formatted json strings in the input are kept as-is (will either be [JSON_STRING](https://wiki.secondlife.com/wiki/JSON_STRING), [JSON_OBJECT](https://wiki.secondlife.com/wiki/JSON_OBJECT), or [JSON_ARRAY](https://wiki.secondlife.com/wiki/JSON_ARRAY)) 
   * all other strings encoded as [JSON_STRING](https://wiki.secondlife.com/wiki/JSON_STRING). Strings are trimmed of whitespace at the beginning and end, as if passed thru [[llStringTrim]]
   * Note in particular that strings containing valid JSON numbers are converted to JSON strings, not left as JSON numbers (BUG-6284). This differs to the treatment that [[llJsonSetValue]] gives to strings that contain JSON numbers, which leaves them as numbers.

To convert a json formatted string into a list use [[llJson2List]].

## Caveats
* Note that string **values** items are interpreted as JSON, not LSL strings. Quotation marks, if required, must be added explicitly. For example, `[[llJson2List]]([[llList2Json]]([JSON_ARRAY](https://wiki.secondlife.com/wiki/JSON_ARRAY), ["bacon", "true", "false", "null"]))` returns the LSL list `["bacon", [JSON_TRUE](https://wiki.secondlife.com/wiki/JSON_TRUE), [JSON_FALSE](https://wiki.secondlife.com/wiki/JSON_FALSE), [JSON_NULL](https://wiki.secondlife.com/wiki/JSON_NULL)]`, while `[[llJson2List]]([[llList2Json]]([JSON_ARRAY](https://wiki.secondlife.com/wiki/JSON_ARRAY), ["\"bacon\"", "\"true\"", "\"false\"", "\"null\""]))` returns the LSL list `["bacon", "true", "false", "null"]`
* llJson2List does not order the JSON alphabetically, like [[llJsonSetValue]] does!

```LSL
default
{
    touch_start(integer total_number)
    {
       string json_msg = llList2Json(JSON_OBJECT, ["C","3","B","2","A","1"]);
        llOwnerSay("llList2Json: " + json_msg); // Output: llList2Json: {"C":"3","B":"2","A":"1"}

        json_msg = llJsonSetValue(json_msg, ["D"], "4");
        llOwnerSay("llJsonSetValue: " + json_msg); // Output: llJsonSetValue: {"A":"1","B":"2","C":"3","D":4}
    }
}
```

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        list items;
        string json;

        items = ["89556747-24cb-43ed-920b-47caed15465f"];
        json = llList2Json(JSON_ARRAY, items);
        // ["89556747-24cb-43ed-920b-47caed15465f"]

        items = ["pi", 3.14, "set", "[1,2,3]", "status", "ok"];
        json = llList2Json(JSON_OBJECT, items);
        // {"pi":3.140000,"set":[1,2,3],"status":"ok"}

        items = [0, 3.14, "[1,2,3]", "{}"];
        json = llList2Json(JSON_ARRAY, items);
        // [0,3.140000,[1,2,3],{}]
    }
}
```
### Example 2
```LSL
string CSV2Json(string csv)
{
    list li = llCSV2List(csv);
    return llList2Json(JSON_ARRAY, li);
}
// This function converts a comma separated values string to a Json array string. 
// CSV strings are often used for link-messages, notecards and they are easier to type as input commands. 
// A Json-Array can store multiple of those as a nested list within the same Json-string via JSON_APPEND.
```
* You could store multiple lists that set different particle effects in the same string. Use LlList2Json() to write the string and llJson2List() to read the particle system defining lists from it. The loss in float-accuracy (Json has BAD float-to-string-conversion) does not matter as much for particle effects.

* You could store multiple lists, that set different llSetPrimitiveparamsFast() values for different situation (like different animation key frames), in the same Json String.

## See Also
### Functions
* [[llJson2List]]
   * [[llJsonGetValue]]
   * [[llJsonSetValue]]
   * [[llJsonValueType]]
### Constants
* [JSON_ARRAY](https://wiki.secondlife.com/wiki/JSON_ARRAY)
   * [JSON_OBJECT](https://wiki.secondlife.com/wiki/JSON_OBJECT)
   * [JSON_INVALID](https://wiki.secondlife.com/wiki/JSON_INVALID)
### Articles
* [Typecast](https://wiki.secondlife.com/wiki/Typecast)
