# [Function](functions): llWhisper( [[integer]] channel, [[string]] msg );
Broadcasts the message msg to all scripts or agents listening on channel within [[llGetEnv]]("whisper_range"), which is 10m on most regions. Agents listen on PUBLIC_CHANNEL (0) and DEBUG_CHANNEL (2147483647). All other channels are for script-to-script communication.

   * [[integer]] **channel** – Chat channel (any 32-bit signed integer value) to whisper the message on.
   * [[string]] **msg** – Text message string to broadcast.

## Caveats
* Text can be a maximum of 1024 bytes. This can convey 1024 ASCII characters, or 512 UTF-8 characters such as á
* Whispers can only be heard within 10 meters of the speaking prim (rather than the root). This is contrary to how [listen](https://wiki.secondlife.com/wiki/listen)s work, where a message can only be heard by any prim in the object if and only if the root prim is capable of hearing it.
* A prim can **not** hear itself, this to prevent problems with recursion. It can however hear other prims within the same object. Use [[llMessageLinked]] instead for intra-prim messaging.

## Examples
### Example 1
If you prefer, you can make use of certain mnemonic constants such as [PUBLIC_CHANNEL](https://wiki.secondlife.com/wiki/PUBLIC_CHANNEL) instead of channel 0 and [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL) instead of channel +2,147,483,647.

```LSL
default
{
    state_entry()
    {
        llWhisper(0, "This is an incredibly useless program.");
    }
}
```
For communicating with the user or owner it is preferable to use [[llOwnerSay]] or [[llInstantMessage]] or [[llRegionSayTo]] as they won't spam other users.

## See Also
### Functions
* [[llListen]]
   * [[llOwnerSay]]
   * [[llRegionSay]] – Sends chat region wide
   * [[llSay]] – Sends chat limited to 20 meters
   * [[llShout]] – Sends chat limited to 100 meters
   * [[llInstantMessage]]
### Events
* [listen](https://wiki.secondlife.com/wiki/listen)
