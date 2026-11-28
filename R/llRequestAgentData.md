# [Function](functions): [[key]] llRequestAgentData( [[key]] id, [[integer]] data );
Asynchronously requests the specified data category (DATA_*) about the agent id. Triggers a dataserver event with the results and returns a key query handle.

   * [[key]] **id** – UUID of the agent.
   * [[integer]] **data** – DATA_* category flag of the requested information.

| **data** Constant | Type | Description |
| :--- | :--- | :--- |

## Caveats
   * This function causes the script to sleep for 0.1 seconds.
* [DATA_BORN](https://wiki.secondlife.com/wiki/DATA_BORN) is not UTC. It is Pacific Time based.
* It's worth restating: if the requested data does not exist - or if the key given is not for an agent - then [dataserver](https://wiki.secondlife.com/wiki/dataserver) will **not** be raised.

## Examples
### Example 1
**DATA_NAME**

```LSL
key owner_key;
key owner_name_query;
string owner_name;

default
{
    state_entry()
    {
        owner_key = llGetOwner();
        owner_name_query = llRequestAgentData(owner_key, DATA_NAME);
    }
    dataserver(key queryid, string data)
    {
        if ( owner_name_query == queryid )
        {
            owner_name = data;
            llSay(0, "The owner of this script is called : " + owner_name );
        }
    }
}//Anylyn Hax 06:19, 23 July 2007 (PDT)
```
### Example 2
**DATA_ONLINE**

```LSL
/*
    Server friendly online status example by Daemonika Nightfire.
    
    It is not a big load for the server to check every 2 minutes if there is an avatar in the region.
    But it is nonsense to trigger a dataserver event for online status when nobody is in the region.
    For this purpose, the script checks the number of avatars in the region on each pass.
*/


key owner;
float repeat = 120.0; // 60 - 120 sec. Recommended, faster than 60 seconds and LL will kick your XXX.

key status_request;
Status()
{
    integer agent_count = llGetRegionAgentCount();
    if(agent_count > 0) // skip the request if nobody is in the region
    {
        status_request = llRequestAgentData(owner, DATA_ONLINE);
    }
}

default
{
    state_entry()
    {
        owner = llGetOwner();
        llSetTimerEvent(repeat);
        Status();
    }

    timer()
    {
        Status();
    }
    
    dataserver(key queryid, string data)
    {
        if(queryid == status_request) 
        {
            // requested data contains the string "0" or "1" for DATA_ONLINE
            // i convert it to an integer and use the boolean as index
            
            //list index = [   0,       1,     2(0+2), 3(1+2)  ]
            list status = ["OFFLINE","ONLINE",<1,0,0>,<0,1,0>];
            
            string text = llList2String(status,(integer)data);    // boolean/index = 0   or 1
            vector color = llList2Vector(status,(integer)data+2); // boolean/index = 0+2 or 1+2
            
            llSetText(text, color, 1.0);
        }
    }
    
    on_rez(integer Dae)
    {
        llResetScript();
    }
}
```

## See Also
### Functions
* [[llGetAgentInfo]]
### Events
* [dataserver](https://wiki.secondlife.com/wiki/dataserver)
