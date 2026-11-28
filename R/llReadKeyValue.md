# [Function](functions): [[key]] llReadKeyValue( [[string]] k );
![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png)
Starts an asynchronous transaction to read the value associated with key k in the experience. Returns a key query handle for the dataserver event. Fails with XP_ERROR_KEY_NOT_FOUND if the key does not exist.

   * [[string]] **k** – Key of the key-value pair to read.

If the key does not exist the [dataserver](https://wiki.secondlife.com/wiki/dataserver) will return a failure along with the error [XP_ERROR_KEY_NOT_FOUND](https://wiki.secondlife.com/wiki/XP_ERROR_KEY_NOT_FOUND).

## Caveats
   * This function requires an [[Experience|Experience-Tools]].

## Examples
### Example 1
```LSL
key trans;
default
{
    state_entry()
    {
        trans = llReadKeyValue("FOO");
    }
    dataserver(key t, string value)
    {
        if (t == trans)
        {
            // our llReadKeyValue transaction is done
            if (llGetSubString(value, 0, 0) == "1")
            {
                // the key-value pair was successfully read
                llSay(0, "New key-value pair value: " + llGetSubString(value, 2, -1));
            }
            else
            {
                // the key-value pair failed to read
                integer error =  (integer)llGetSubString(value, 2, -1);
                llSay(0, "Key-value failed to read: " + llGetExperienceErrorMessage(error));
            }
        } 
    }
}
```

## See Also
### Functions
* [[llGetExperienceErrorMessage]]
* [[llCreateKeyValue]]
* [[llReadKeyValue]]
* [[llUpdateKeyValue]]
* [[llDeleteKeyValue]]
* [[llDataSizeKeyValue]]
* [[llKeyCountKeyValue]]
* [[llKeysKeyValue]]
