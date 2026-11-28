# [Function](functions): [[key]] llDeleteKeyValue( [[string]] k );
![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png)
Starts an asynchronous transaction to delete the key-value pair associated with key k in the experience. Returns a key query handle for the dataserver event.

   * [[string]] **k** – Key of the key-value pair to delete.

If the key does not exist the [dataserver](https://wiki.secondlife.com/wiki/dataserver) will return a failure along with the error [XP_ERROR_STORAGE_EXCEPTION](https://wiki.secondlife.com/wiki/XP_ERROR_STORAGE_EXCEPTION).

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
        trans = llDeleteKeyValue("FOO");
    }

    dataserver(key t, string value)
    {
        if (t == trans)
        {
            // our llDeleteKeyValue transaction is done
            list result = llCSV2List(value);
            if (llList2Integer(result, 0) == 1)
            {
                // the key-value pair was successfully deleted
                llSay(0, "New key-value pair was deleted");
            }
            else
            {
                // the key-value pair was not deleted
                llSay(0, "Key-value failed to delete: " + llList2String(result, 1) );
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
