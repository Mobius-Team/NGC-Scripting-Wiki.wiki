# [Function](functions): llOpenRemoteDataChannel();
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Deprecated. Creates a channel to listen for incoming XML-RPC calls, triggering a remote_data event with the channel ID once available.

## Caveats
   * This function causes the script to sleep for 1 second.
   * This function is deprecated.
* **XML-RPC should not be used anymore.  Use http-in instead, see [LSL_http_server](https://wiki.secondlife.com/wiki/LSL_http_server).**
* If an object moves from one region to another it must re-open the channel
   * The object will get the *same* channel as before, but without re-opening no requests will get through
* Any channel that is not used for 14 days will be cleaned up.
   * May be advisable to somewhat regularly (before expected use or on a regular schedule) check that the channel is good and hasn't changed by calling llOpenRemoteDataChannel and comparing to the previous channel.
* Note: XML-RPC requests often time-out due to the front-end server being overloaded.  LL has continued to upgrade the server hardware periodically, but it has remained unreliable.  LL developers have advised that the XML-RPC design isn't scalable (due to the single server bottle-neck) and that the service is "deprecated".  They suggest using [HTTP Polling](https://wiki.secondlife.com/wiki/HTTP_Polling) as an alternative.  If an XML-RPC request does time-out the script's remote_data event may or may not be triggered (and any script response is lost).

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llOpenRemoteDataChannel();
    }
    changed(integer c)
    {
        if(c & (CHANGED_REGION | CHANGED_TELEPORT))
            llOpenRemoteDataChannel();
    }
    remote_data( integer event_type, key channel, key message_id, string sender, integer idata, string sdata )
    {
        if (event_type == REMOTE_DATA_CHANNEL) { // channel created
        }
    }
}
```
