# [Function](functions): [[string]] llToUpper( [[string]] src );
Returns an uppercase copy of the string src. Converts all unicode characters, not just ASCII.

   * [[string]] **src** – Source string to convert.

The opposite is [[llToLower]].

## Caveats
* There is no Linden Library "llToProperCase", which would return *[correctly](http://en.wikipedia.org/wiki/Sentence_case)* capitalized strings; However, there are user functions that do this: [ToNormal](https://wiki.secondlife.com/wiki/User:Fred_Gandt/Scripts/Functions#ToNormal)
* The function also works for many characters outside the 7-bit ASCII range, especially latin, cyrillic and greek, but not all characters tagged as "lowercase" in the Unicode specification are converted.

## Examples
### Example 1
```LSL
string msg = "I like candy!";
string p = llToUpper(msg);
llOwnerSay(p);//Will say "I LIKE CANDY!"
```

## See Also
### Functions
* [[llToLower]]
