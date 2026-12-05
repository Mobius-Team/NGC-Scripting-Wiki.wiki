# [Event](events): remote_data( [[integer]] event_type, [[key]] channel, [[key]] message_id, [[string]] sender, [[integer]] idata, [[string]] sdata ){ ; }
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Deprecated. Triggered by incoming XML-RPC calls, passing event_type, channel, message_id, sender, idata, and sdata.

* [[integer]] **event_type** – Integer constant representing the type of XML-RPC event.
* [[key]] **channel** – XML-RPC channel ID key.
* [[key]] **message_id** – XML-RPC message ID key.
* [[string]] **sender** – XML-RPC sender string.
* [[integer]] **idata** – Payload integer data.
* [[string]] **sdata** – Payload string data.

| Event Type | Description |   |
| :--- | :--- | :--- |
| REMOTE_DATA_CHANNEL | 1 |   |
| REMOTE_DATA_REQUEST | 2 |   |
| REMOTE_DATA_REPLY | 3 |   |

## See Also
### Functions
* [[llRemoteDataReply]]
