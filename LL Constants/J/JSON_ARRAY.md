# [Constant](constants): [[string]] JSON_ARRAY = \u{FDD2};
Used with [[llList2Json]] to indicate that the provided list should be encoded and returned as a string-serialized JSON array.

|  |  |
| :---: | :---- |
| Type | [[string]] |
| Value | `"\u{FDD2}"` |
| Used with | [[llList2Json]] |

## Examples
### Example 1
Showing usage to form a Json array:

```LSL
string jsonText;

default
{
	state_entry()
	{
		jsonText = llList2Json(JSON_ARRAY, ["A", 3, "B", <1.0,1.0,1.0>, "C", "A phrase", "D", PI]);
	}
	touch_start(integer total_number)
	{
		// In the resulting Json array, all Values are separated by a comma (,).
		llOwnerSay(jsonText); //  ["A",3,"B","<1.000000, 1.000000, 1.000000>","C","A phrase","D",3.141593]
	}
}
```
### Example 2
Showing usage to determine if a Value within a Json text is an array:

```LSL
string jsonText;

default
{
	state_entry()
	{
		// Set jsonText to [3,{"A":77,"B":66},"A phrase"]
		// A Json array whose second element is a Json object
		jsonText = "[3,{\"A\":77,\"B\":66},\"A phrase\"]";
		llOwnerSay(jsonText);
	}
	touch_start(integer total_number)
	{
		// Test the entirety of the Json text to see if it's an array
		// Note use of the empty list for this
		if (llJsonValueType(jsonText, []) == JSON_ARRAY)
		{
			llOwnerSay("The supplied string is a Json array."); // TRUE
		} else {
			llOwnerSay("The supplied string is not a Json array.");
		}

		// Test second element of the array
		if (llJsonValueType(jsonText, [1]) == JSON_ARRAY)
		{
			llOwnerSay("The second element of the array is a Json array.");
		} else {
			llOwnerSay("The second element of the array is not a Json array."); // TRUE
		}
	}
}
```

## See Also
### Functions
* [[llList2Json]]
* [[llJsonValueType]]
