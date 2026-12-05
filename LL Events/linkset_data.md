# [Event](events): linkset_data( [[integer]] action, [[string]] name, [[string]] value ){ ; }
Fires in all scripts in the linkset whenever the linkset datastore is modified via an llLinksetData function. Passes the action taken, the affected key name, and the new value.

* [[integer]] **action** – Action taken ([[LINKSETDATA_UPDATE]], [[LINKSETDATA_DELETE]], [[LINKSETDATA_MULTIDELETE]], or [[LINKSETDATA_RESET]]).
* [[string]] **name** – Name of the modified key (a comma-separated list of keys for [[LINKSETDATA_MULTIDELETE]], or empty for [[LINKSETDATA_RESET]]).
* [[string]] **value** – New value of the key (empty if the key was deleted or is protected).

## Examples
### Example 1
```LSL
default
{
    linkset_data(integer action, string name, string value)
    {
        if (action == LINKSETDATA_RESET)
        {
            llOwnerSay("Link set datastore has been cleared.");
            // name and value will both be empty strings, ""
        }
        else if (action == LINKSETDATA_DELETE)
        {
            llOwnerSay("Link set datastore key \"" + name + "\" has been deleted.");
            // value is an empty string, ""
        }
        else if (action == LINKSETDATA_UPDATE)
        {
            llOwnerSay("Link set datastore key \"" + name + "\" = \"" + value + "\".");
        }
    }
}
```

## See Also
### Functions
* [[llLinksetDataDelete]]
* [[llLinksetDataReset]]
* [[llLinksetDataWrite]]
* [[llLinksetDataWriteProtected]]
