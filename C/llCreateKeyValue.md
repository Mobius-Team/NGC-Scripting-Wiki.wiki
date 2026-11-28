# [Function](functions): [[key]] llCreateKeyValue( [[string]] k, [[string]] v );
![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png)
Starts an asynchronous transaction to create a key-value pair (k and v) associated with the script's experience. Returns a key query handle for the dataserver event. Fails with XP_ERROR_STORAGE_EXCEPTION if the key already exists.

   * [[string]] **k** – Unique key name for the key-value pair.
   * [[string]] **v** – Value for the key-value pair (maximum 2047 characters, or 4095 characters if using Mono).

If the key already exists the [dataserver](https://wiki.secondlife.com/wiki/dataserver) will return a failure along with the error [XP_ERROR_STORAGE_EXCEPTION](https://wiki.secondlife.com/wiki/XP_ERROR_STORAGE_EXCEPTION).

As of Jan 1, 2016 maximum bytes is 1011 for key and 4095 for value for both LSO and Mono scripts.

## Caveats
   * This function requires an [[Experience|Experience-Tools]].
* It is recommended that keys do not contain commas due to [[llKeysKeyValue]] returning keys in CSV format.

## Examples
### Example 1
```LSL
key trans;
default
{
    touch_start(integer total_number)
    {
        trans = llCreateKeyValue("FOO", "BAR");
    }



    dataserver(key t, string value)
    {
        if (t == trans)
        {
            // our llCreateKeyValue transaction is done
            integer result = (integer)llGetSubString(value, 0, 0);
            if (result == 1)
            {
                // the key-value pair was successfully created
                llSay(0, "New key-value pair was created");
            }
            else
            {
                // the key-value pair was not created
                integer error = (integer)(llGetSubString(value, 2, -1));
                llSay(0, "Key-value failed to create: " + llGetExperienceErrorMessage(error));
            }
        }
    } 
}
```

## See Also
### Functions
* [[llGetExperienceErrorMessage]]
* [[llReadKeyValue]]
* [[llUpdateKeyValue]]
* [[llDeleteKeyValue]]
* [[llDataSizeKeyValue]]
* [[llKeyCountKeyValue]]
* [[llKeysKeyValue]]
