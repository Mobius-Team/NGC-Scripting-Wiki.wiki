# [Function](functions): [[string]] llXorBase64StringsCorrect( [[string]] str1, [[string]] str2 );
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Deprecated (use [[llXorBase64]] instead). Correctly performs (unless nulls are present) a bitwise exclusive OR (XOR) on Base64 strings str1 and str2.

   * [[string]] **str1** – First Base64 string.
   * [[string]] **str2** – Second Base64 string (will repeat if shorter than str1).

**str2** repeats if it is shorter than **str1**. If the inputs are not Base64 strings the result will be erratic.

## Caveats
   * This function is deprecated; use [[llXorBase64]] instead.
* During the conversion to a byte array the last `(bitcount % 8)` are discarded from both **str1** and **str2**. See [Implementation](https://wiki.secondlife.com/wiki/#Implementation) for details.
* Considers any null encountered in **str2** to mark the end of **str2**.
