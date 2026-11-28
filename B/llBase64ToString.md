# [Function](functions): [[string]] llBase64ToString( [[string]] str );
Decodes the Base64-encoded string str into a conventional string, interpreting the bytes as a UTF-8 character sequence. Unprintable characters are converted to question marks.

   * [[string]] **str** – Base64-encoded string to decode.

## Caveats
* If the conversion creates any unprintable characters, they are converted to spaces.
* Converts invalid characters into question marks ('?').

## Examples
### Example 1
```LSL
default {
    state_entry()
    {
        string test = llBase64ToString("U2VjcmV0Ok9wZW4=");
        llSay(0,test );
    }
}
```
### Example 2
This can be used in [Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication), such as this login:

```
GET / HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 5.2)
Host: www.example.com
Authorization: Basic U2VjcmV0Ok9wZW4=
```

```LSL
llBase64ToString("U2VjcmV0Ok9wZW4="); //will return the string "Secret:Open"
```

## See Also
### Functions
* [[llXorBase64]] – Article also discusses xor based Cryptography.
   * [[llStringToBase64]]
   * [[llBase64ToInteger]]
### Articles
* Base64
