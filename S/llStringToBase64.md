# [Function](functions): [[string]] llStringToBase64( [[string]] str );
Returns the Base64 representation string of str, interpreting it as a UTF-8 byte sequence.

   * [[string]] **str** – Source string to encode.

If extra bits are needed to complete the last base64 symbol, those extra bits will be zero.

To go in the other direction, use [[llBase64ToString]].

## Examples
### Example 1
```LSL
integer getStringBytes(string msg) {
    return (llStringLength((string)llParseString2List(llStringToBase64(msg), ["="], [])) * 3) >> 2;
}
```

## See Also
### Functions
* [[llBase64ToString]]
   * [[llBase64ToInteger]]
   * [[llIntegerToBase64]]
   * [[llXorBase64]]
