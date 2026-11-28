# [Function](functions): llSensorRepeat( [[string]] name, [[key]] id, [[integer]] type, [[float]] radius, [[float]] arc, [[float]] rate );
Sets up a repeating periodic scan every rate seconds for name and id of type within radius meters and arc radians of the forward vector. Results trigger sensor or no_sensor events.

   * [[string]] **name** – Specific object or avatar name to filter for (or empty string for no filter).
   * [[key]] **id** – UUID of the group, avatar, or object to filter by (or NULL_KEY for no filter).
   * [[integer]] **type** – Integer bitfield type mask containing AGENT, AGENT_BY_LEGACY_NAME, AGENT_BY_USERNAME, ACTIVE, PASSIVE, or SCRIPTED (0 for no filter).
   * [[float]] **radius** – Maximum distance in meters to scan (range [0.0, 96.0]).
   * [[float]] **arc** – Maximum angle in radians relative to the local X-axis to scan (range [0.0, PI]).
   * [[float]] **rate** – Interval in seconds between repeated scans.

If **name**, **id**, and/or **type** are empty or 0, they are ignored.

If **id** is an invalid key or [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY) it is treated as empty.

Depending upon which AGENT* flag is used determines the format requirements for **name**

See: [llSensor](http://www.lslwiki.net/lslwiki/wakka.php?wakka=llSensor) for an excellent explanation of **arc**.

## Caveats
* The repeat of the sensor event is adversely affected by [[time dilation|llGetRegionTimeDilation]] (lag).
* Sensors placed in the root prim of attachments will use the direction the avatar is facing as their forward vector. In mouselook, this means that it will be wherever the avatar is looking, while out of mouselook, this means whichever way the avatar is pointing. This does not include where the avatar's head is pointing, or what animation the avatar is doing, just the direction the avatar would move in if you walked forward. This is the case, regardless of where the object is attached.
* Sensors placed in prims other than the root prim of an attachment will have their forward direction offset relative to the root prim's forward direction, e.g. a sensor in a prim whose +X direction is the reverse of the root +X will look backward.
* Only the most recent [sensor](https://wiki.secondlife.com/wiki/sensor) event is queued. Previous sensor events are replaced.
* A repeating sensor does not persist across a state change.
* [[llSensorRepeat]] can occasionally detect outside of it's specified range every few cycles when used near sim borders. [[llSensor]] in a [timer](https://wiki.secondlife.com/wiki/timer) does not.
* Only one or zero llSensorRepeats can be active per script. If llSensorRepeat is called a second time without calling [[llSensorRemove]], the first llSensorRepeat is deactivated and the second one replaces it

## Examples
### Example 1
```LSL
// Written by Steamy Latte.
// Scans every 30 seconds for visitors within 10 meters.
// Reports new visitors to object owner when she is in range.

string AllAgents;

default
{
    state_entry()
    {
        // arc=PI is a sphere, you could look more narrowly in the direction object is facing with PI/2, PI/4 etc.
        // don't repeat this too often to avoid lag.
        llSensorRepeat("", "", AGENT_BY_LEGACY_NAME, 10.0, PI, 30.0);
    }
    sensor(integer num_detected)
    {
        string thisAgent;
        integer agentNum;
        for (agentNum=0; agentNum<num_detected; agentNum++)
        {
            thisAgent = llDetectedName(agentNum);
            if (llDetectedKey(agentNum) == llGetOwner())
            {
                if (AllAgents != "")
                {
                    llOwnerSay("We've had the following visitors:" + AllAgents);
                    AllAgents = "";
                }
            }
            else if (llSubStringIndex(AllAgents+"\n", "\n"+thisAgent+"\n") < 0)
            {
                AllAgents = AllAgents + "\n" + thisAgent;
            }
        }
    }
}
```
### Example 2
```LSL
// Written by Evans Love.
// (Limited to most recent 200 names by Void Singer to prevent eventual Stack/Heap Collision + clean up)
// Continuously scans for visitors within 10 meters and reports new visitors to object owner.
//-------------------------------------------------------------------------------------

integer RESPONSE_CHANNEL = -100;
float   SCAN_RANGE       = 10.0;
float   SCAN_INTERVAL    = 20.0;
list    VISITOR_LIST;

default
{
    state_entry()
    {
        llSensorRepeat("", NULL_KEY, AGENT_BY_LEGACY_NAME, SCAN_RANGE, PI, SCAN_INTERVAL);
    }

    sensor(integer number_detected)
    {
        integer agent_number;

//      iterate through all detected agents
        for (; agent_number < number_detected; agent_number++)
        {
            string  this_agent_name = llDetectedName(agent_number);
            key     this_agent_key  = llDetectedKey(agent_number);

//          if the agent is not found on the list
            if (llListFindList(VISITOR_LIST, [this_agent_name]) == -1)
            {
//              add her/him and make the list hold the last 200 visitors
                VISITOR_LIST = [this_agent_name] + llList2List(VISITOR_LIST, 0, 198);

                llDialog(this_agent_key, "Welcome!", ["Ok"], RESPONSE_CHANNEL);

                llOwnerSay(this_agent_name);
            }
//          else agent is already on the list
        }

    }
}
```

## Notes
You might want to use [[llGetAgentList]] instead of using sensors to get a list of all avatars within the same parcel or region.

## See Also
### Functions
* [[llSensor]] – Runs a sensor once
   * [[llSensorRemove]] – Stops the llSensorRepeat timer
   * [[llOverMyLand]] – What happens over owners land
### Events
* [sensor](https://wiki.secondlife.com/wiki/sensor) – Triggered when a sensor detects something
   * [no_sensor](https://wiki.secondlife.com/wiki/no_sensor) – Triggered when a sensor detects nothing
