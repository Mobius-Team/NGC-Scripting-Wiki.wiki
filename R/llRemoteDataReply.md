# [Function](functions): llRemoteDataReply( [[key]] channel, [[key]] message_id, [[string]] sdata, [[integer]] idata );
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Deprecated. Sends an XML-RPC reply on channel to message_id with payload string sdata and integer idata.

   * [[key]] **channel** – XML-RPC channel ID.
   * [[key]] **message_id** – XML-RPC message ID.
   * [[string]] **sdata** – String payload data to reply with.
   * [[integer]] **idata** – Integer payload data to reply with.

## Caveats
   * This function causes the script to sleep for 3 seconds.
   * This function is deprecated.

## See Also
### Events
* [remote_data](https://wiki.secondlife.com/wiki/remote_data)
