# [Function](functions): [[key]] llSendRemoteData( [[key]] channel, [[string]] dest, [[integer]] idata, [[string]] sdata );
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Deprecated. Sends an XML-RPC request to dest on channel, containing the channel ID as a string, integer idata, and string sdata. Returns a key representing the message_id.

   * [[key]] **channel** – XML-RPC channel ID.
   * [[string]] **dest** – Destination XML-RPC URL or server.
   * [[integer]] **idata** – Integer payload data.
   * [[string]] **sdata** – String payload data.

## Caveats
   * This function causes the script to sleep for 3 seconds.
   * This function is deprecated.
