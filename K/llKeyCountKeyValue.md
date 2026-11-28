# [Function](functions): [[key]] llKeyCountKeyValue();
![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png)
Starts an asynchronous transaction requesting the total count of keys in the experience data store. Returns a key query handle for the dataserver event.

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
        trans = llKeyCountKeyValue();
    }


    dataserver(key t, string value)
    {
        if (t == trans)
        {
            // our llKeyCountKeyValue transaction is done
            list result = llCSV2List(value);
            if (llList2Integer(result, 0) == 1)
            {
                // data size retrieved
                llSay(0, "Keys in use: "+llList2String(result, 1));
            }
            else
            {
                // key count failed
                llSay(0, "Key-value failed to count keys: " + llList2String(result, 1) );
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
