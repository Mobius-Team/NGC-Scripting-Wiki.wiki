# [Function](functions): [[string]] llXorBase64Strings( [[string]] str1, [[string]] str2 );
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Deprecated (use [[llXorBase64]] instead). Retained for backwards compatibility. Incorrectly performs a bitwise exclusive OR (XOR) on Base64 strings str1 and str2.

   * [[string]] **str1** – First Base64 string.
   * [[string]] **str2** – Second Base64 string (will repeat if shorter than str1).

**s2** repeats if it is shorter than **s1**. Retained for backwards compatibility.

## Caveats
   * This function causes the script to sleep for 0.3 seconds.
   * This function is deprecated; use [[llXorBase64]] instead.
* **Incorrectly performs an exclusive or on two Base64 strings and returns a Base64 string**
   * Use [[llXorBase64]] instead.

## See Also
### Functions
* [[llXorBase64]]
