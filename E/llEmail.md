# [Function](functions): llEmail( [[string]] address, [[string]] subject, [[string]] msg );
Sends an email with the given destination address, subject, and body msg. The email will be sent from `{ll.GetKey()}@lsl.secondlife.com`. This can be used for script communication; see [[llGetNextEmail]]()

* [[string]] **address** – Destination email address.
* [[string]] **subject** – Subject of the email.
* [[string]] **msg** – Message body of the email.

The **message** is prefixed with information about the [prim](https://wiki.secondlife.com/wiki/Primitive) sending the email.

**Template**

```
Object-Name: *prim*
Region: *simname* (*simpos.x*, *simpos.y*)
Local-Position: (*primpos.x*, *primpos.y*, *primpos.z*)

*message*
```

**Example**

```
Object-Name: Object
Region: Gibson (254976, 256000)
Local-Position: (117, 129, 50)

The real message starts here.
```

The entire message (including the address, subject and other miscellaneous fields) can't be longer than 4096 bytes combined.

## Caveats
* This function causes the script to sleep for 20 seconds.
* If you're sending to the [object](https://wiki.secondlife.com/wiki/object) [owner](https://wiki.secondlife.com/wiki/Category:LSL_Owner), prefer the llTargetedEmail method.
* There is a limit to the number of email messages an object can send in a given amount of time. 
* There is a limit of 500 messages from a single [agent](https://wiki.secondlife.com/wiki/agent)'s objects in a one-hour period.
* The 4096-byte size limit includes the subject line and automatically added text.  The practical maximum body size is approximately 3600 bytes.
* (Sept-2008) The Email Throttle was modified slightly, Per Prospero Linden's comments:
  
> "there has long been a throttle that makes a single script sleep for 20 seconds after sending an email. The new throttle is per user... some were using many, many different [scripts](https://wiki.secondlife.com/wiki/scripts) to send spam. (the new throttle applies) when the destination is outside of Second Life. I know that messages within the same [region](https://wiki.secondlife.com/wiki/region) were not throttled (beyond the 20-second delay), and I *believe* that messages between different [sims](https://wiki.secondlife.com/wiki/simulator) were not throttled (between the 20-second delay)."

* Due to the bug SVC-23 (present since 2005), objects may stop receiving emails completely until either the region is restarted or the object crosses a region boundary (resetting the script doesn't help).  Emails sent may eventually be received after a restart/region-cross.  Hence, don't rely on this function for reliable inter-region messaging.
* Due to bug BUG-229767, an object's email queue can still become suspended until the object crosses a region border (neither a region restart nor a script reset helps). First analysis has revealed a potential workaround, by implementing a delay of about 30 seconds before first trying to send email to a freshly rezzed script - apparently registering the [[email(...)|email]] event handler can take quite some time, and emails arriving prior to said registry process is what gets the entire queue stuck. Official Linden Lab response still pending.
* Due to the bug SVC-391, [[llEmail]] will silently fail (no mail will arrive) when [non-ASCII](https://en.wikipedia.org/wiki/ASCII) characters are present in the subject. However, non-ASCII characters in the message body will be replaced by Mono.

## Examples
### Example 1
```LSL
string emailAddress = "somebody@example.com";
string emailHeader = "Someone touched me!";

default
{
    touch_start(integer num_detected)
    {
        // llSay(PUBLIC_CHANNEL, "Sending eMail report now, this will take ~20 seconds.");

        key id = llDetectedKey(0);
        string name = llDetectedName(0);

        llEmail(emailAddress, emailHeader,
            "I was touched by: '" + name + "' (" + (string)id + ").");

        // llSay(PUBLIC_CHANNEL, "Email has been sent.");
    }
}
```

## Notes
* Because of the long delay on this function, it is often called from a second script triggered by [[link_message]].
* If you are sending email to a prim within Second Life, its address is Mono
   * Which means if the key returned by [[llGetKey]] is "Mono", then its email address is "Mono".
   * Agents do not have fixed email addresses, use [[llInstantMessage]] or [[llOwnerSay]] (If the agent or object are *known* to be in the same region, then you can use [[llRegionSayTo]] instead.).

### Prim2Prim Email

In LSL you can both send email with [[llEmail]] and receive it with the [[email]] event.

The email event is triggered with five pieces of information:

When receiving a message sent with [[llEmail]] it helps to separate the message from the prefixed header. The header and original message body are separated by Mono

```LSL
integer divide = llSubStringIndex(message, "\n\n");
string header = llDeleteSubString(message, divide, -1);
message = llDeleteSubString(message, 0, divide + 1);
```

To get just one of the header items, do this:

```LSL
list lines = llParseStringKeepNulls(header, ["\n"], []);
string objname_line  = llList2String(lines, 0);
string region_line   = llList2String(lines, 1);
string localpos_line = llList2String(lines, 2);
```

To get a pure region name, do this:

```LSL
string region_name = llStringTrim(
            (string)llDeleteSubList(
                llParseStringKeepNulls(
                    llDeleteSubString(region_line, 0, 12),
                    [], 
                    ["("]
                ), -2, -1), STRING_TRIM);
```

This application uses email to have objects check with a central server to see if the owner has the latest version. In the objects:

```LSL
string version = "1"; //
string type = "lolcube";
default
{
    on_rez(integer start_param)
    {
        llEmail("5a634b27-f032-283f-2df2-55ead7724b23@lsl.secondlife.com",
            version,
            (string)llGetOwner() + "," + type);
    }
}
```

The server:

```LSL
default
{
    state_entry()
    {
        llSetTimerEvent(15.0);
    }
    
    timer()
    {
        llGetNextEmail("", "");
    }
    
    email(string time, string address, string version, string message, integer num_left)
    {    
        if ((integer)version < 2)
        {
            list info = llCSV2List(llDeleteSubString(message, 0, llSubStringIndex(message, "\n\n") + 1));
            llGiveInventory(llList2Key(info, 0), llList2String(info, 1));
        }
        
        if (num_left)
            llGetNextEmail("","");
    }
}
```

```LSL
email(string time, string address, string subj, string message, integer num_left)
{
    if (llGetSubString(address, -19, -1) == "@lsl.secondlife.com") //trim the header
        message = llDeleteSubString(message, 0, llSubStringIndex(message, "\n\n") + 1);
}
```

Get the region name and object position of the object that sent the email:

```LSL
string region = llList2String(llParseString2List(message, ["Region: "," ("], []),1);
vector position = (vector) ("<" + llList2String(llParseString2List(message, ["Local-Position: (",")\n\n"], []),1) + ">");
```

## See Also
### Functions
* [[llGetNextEmail]]
* [[llMessageLinked]]
### Events
* [[email]]
* [link message](https://wiki.secondlife.com/wiki/link_message)
### Articles
* [IM to email](https://wiki.secondlife.com/wiki/IM_to_email)
* [Postcards](https://wiki.secondlife.com/wiki/Postcards)
