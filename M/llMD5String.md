# [Function](functions): [[string]] llMD5String( [[string]] src, [[integer]] nonce );
Returns a string of 32 hex characters representing the MD5 checksum of src salted with nonce (formatted as ':' + nonce).

   * [[string]] **src** – Source string to hash.
   * [[integer]] **nonce** – Nonce string used as a salt.

**nonce** is casted to string, then appended to **src** after a colon (`**src** + ":" + **nonce**`).  This is important to know if you are calculating a hash in another language and wish to compare with one calculated in LSL. It could be written as `MD5Hash(**src** + ":" + **nonce**)`

The character encoding used by llMD5String is the UTF-8 format.

## Examples
### Example 1
```LSL
llSay(0, llMD5String("Hello, Avatar!", 0)); // returns 112abd47ceaae1c05a826828650434a6
```
### Example 2
### Linux Example

```LSL
$ echo -n 'Hello, Avatar!:0' | openssl md5
112abd47ceaae1c05a826828650434a6
```

## See Also
### Functions
* [[llSHA1String]]
   * [[llSHA256String]]
