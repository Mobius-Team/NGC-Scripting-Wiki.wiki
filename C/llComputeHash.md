# [Function](functions): [[string]] llComputeHash( [[string]] message, [[string]] algorithm );
Returns a hex-encoded hash digest string of message using the specified cryptographic algorithm.

   * [[string]] **message** – Message string to be hashed.
   * [[string]] **algorithm** – Cryptographic digest algorithm to use (e.g., md5, sha1, sha224, sha256, sha384, or sha512).

Supported values of **algorithm** are **md5**, **md5_sha1**, **sha1**, **sha224**, **sha256**, **sha384**, **sha512**.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llOwnerSay("Ready");
    }

    touch_start(integer touch_count)
    {
        string message = "your-test-message-here";

        list algorithms = ["md5", "md5_sha1", "sha1", "sha224", "sha256", "sha384", "sha512" ];
        
        integer num_algorithms = llGetListLength(algorithms);
        llOwnerSay("message='" + message + "'");
        
        integer i = 0;
        for (i = 0; i < num_algorithms; ++i)
        {
            string algorithm = llList2String(algorithms, i);
            string hash = llComputeHash(message, algorithm);
            llOwnerSay(algorithm + " : " + hash);
        }
    }
}
```

## See Also
### Functions
* [[llSignRSA]]
   * [[llVerifyRSA]]
   * [[llHMAC]]
   * [[llSHA1String]]
   * [[llSHA256String]]
   * [[llMD5String]]
