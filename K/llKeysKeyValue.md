# [Function](functions): [[key]] llKeysKeyValue( [[integer]] first, [[integer]] count );
![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png)
Starts an asynchronous transaction to retrieve count keys from the experience data store starting at the zero-based index first. Returns a key query handle for the dataserver event. Fails with XP_ERROR_KEY_NOT_FOUND if out of bounds.

   * [[integer]] **first** – Zero-based start index of the keys to retrieve.
   * [[integer]] **count** – Number of keys to retrieve.

This function will attempt to retrieve the number of keys requested but may return less if there are not enough to fulfill the full amount requested or if the list is too large. The length of the returned list is limited to 4097 characters (the success flag "1" and 4096 characters).  The order keys are returned is not guaranteed but is stable between subsequent calls as long as no keys are added or removed.

The error [XP_ERROR_KEY_NOT_FOUND](https://wiki.secondlife.com/wiki/XP_ERROR_KEY_NOT_FOUND) is returned if there index given is greater than or equal to the number of keys.

## Caveats
   * This function requires an [[Experience|Experience-Tools]].
* It is recommended that keys do not contain commas due to this function returning keys in CSV format.

## Examples
### Example 1
```LSL
key trans;
default
{
    state_entry()
    {
        // retrieve the first 10 keys
        trans = llKeysKeyValue(0, 10);
    }

    dataserver(key t, string value)
    {
        if (t == trans)
        {
            // our llKeysKeyValue transaction is done
            list result = llCSV2List(value);
            if (llList2Integer(result, 0) == 1)
            {
                llSay(0, "Keys retrieved: "+(string)llGetSubString(value, 2, -1));
            }
            else if (llList2Integer(result, 1) == XP_ERROR_KEY_NOT_FOUND)
            {
                // no more keys
                llSay(0, "No more keys" );
            }
            else
            {
                // keys request failed
                llSay(0, "Key-value failed to request keys: " + llGetExperienceErrorMessage(llList2Integer(result, 1)) );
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
