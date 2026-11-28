# [Function](functions): [[list]] llJson2List( [[string]] src );
Parses the JSON string src and returns a list representing its top-level elements.

   * [[string]] **src** – JSON string to parse.

See [Json_usage_in_LSL](https://wiki.secondlife.com/wiki/Json_usage_in_LSL)
* If the json represents a single item (number, string, true, false or null) then a list with 1 item will be returned.
* If the json represents an object then a strided list of key, value pairs is returned. All values that are objects or arrays are returned as json strings.
* If the json represents an array then a list of all items is returned. All values that are objects or arrays are returned as json strings.

To convert a list into a json formatted string use [[llList2Json]].

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        list items;

        string value = "89556747-24cb-43ed-920b-47caed15465f";
        items = llJson2List(value);
        // ["89556747-24cb-43ed-920b-47caed15465f"]

        string object = "{\"pi\": 3.14, \"set\": [1,2,3], \"status\": \"ok\"}";
        items = llJson2List(object);
        // ["pi", 3.140000, "set", "[1,2,3]", "status", "ok"]

        string array = "[0, 3.14, [1,2,3], {}]";
        items = llJson2List(array);
        // [0, 3.140000, "[1,2,3]", "{}"]
    }
}
```

## See Also
### Functions
* [[llList2Json]]
   * [[llJsonGetValue]]
   * [[llJsonSetValue]]
   * [[llJsonValueType]]
### Articles
* [Typecast](https://wiki.secondlife.com/wiki/Typecast)
