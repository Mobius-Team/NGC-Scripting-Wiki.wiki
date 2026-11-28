# [Function](functions): [[string]] llToLower( [[string]] src );
Returns a lowercase copy of the string src. Converts all unicode characters, not just ASCII.

   * [[string]] **src** – Source string to convert.

The opposite is [[llToUpper]].

## Caveats
* There is no Linden Library "llToProperCase", which would return *[correctly](http://en.wikipedia.org/wiki/Sentence_case)* capitalized strings; However, there are user functions that do this: [ToNormal](https://wiki.secondlife.com/wiki/User:Fred_Gandt/Scripts/Functions#ToNormal)
* The function also works for many characters outside the 7-bit ASCII range, especially latin, cyrillic and greek, but not all characters tagged as "uppercase" in the Unicode specification are converted.

## Examples
### Example 1
```LSL
string msg = "I like CANDY!";
string p = llToLower(msg);
llOwnerSay(p);//Will say "i like candy!"
```

## See Also
### Functions
* [[llToUpper]]
