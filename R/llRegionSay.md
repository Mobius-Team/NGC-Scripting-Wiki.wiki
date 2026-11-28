# [Function](functions): llRegionSay( [[integer]] channel, [[string]] msg );
Broadcasts the message msg to all scripts listening on channel Channel within the region. PUBLIC_CHANNEL (0) cannot be used, so, only scripts can receive the message.

   * [[integer]] **channel** – Chat channel (any 32-bit signed integer value except zero) to chat the message on.
   * [[string]] **msg** – Text message string to broadcast.

Regardless of where the prim is, the message will not travel over region borders.

## Caveats
* This function cannot transmit on  channel 0, this is a design feature and not a bug.
* If **msg** is longer than 1024 characters it is truncated to 1024 characters. (Note that in Mono, each character occupies 2 memory bytes).
* A prim can **not** hear itself, this to prevent problems with recursion. It can however hear other prims within the same object. Use [[llMessageLinked]] instead for intra-prim messaging.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llRegionSay(25,"This is an incredibly useless program." );
    }
}
```
To avoid making your object spam its neighborhood, use [[llOwnerSay]] or [[llInstantMessage]].

## Notes
If one object 'says' something to another object (e.g., a button that, when touched,
turns on a lamp), consider a very negative channel, e.g.,

```LSL
    llRegionSay(-5243212,"turn on");
```

Using negative channels for script communications remains a common practice because, prior to September 2016, the standard SL client was unable to chat on negative channels. The only way to do so prior to [[llTextBox]] was to use [[llDialog]] which was limited to 24 bytes. However, since 2016, viewers have been able to chat on negative channels, with messages capped to 254 bytes.

If DEBUG_CHANNEL is used as **channel**, the script will say **msg** to the Script Warning/Error window. 

If you wish two objects owned by the same person to communicate within a SIM, one idea is to make both scripts compute the channel based on the owner UUID. e.g. :-

```LSL
    gChannel = 0x80000000 | (integer) ( "0x" + (string) llGetOwner() );
```

* As of 1.18.3, using llRegionSay on the  will wrap around and display on channel 0, with a range of 100m.

## See Also
### Functions
* [[llListen]]
   * [[llRegionSayTo]] – Sends chat directly to specified target within region
   * [[llOwnerSay]] – Sends chat to the owner only
   * [[llWhisper]] – Sends chat limited to 10 meters
   * [[llSay]] – Sends chat limited to 20 meters
   * [[llShout]] – Sends chat limited to 100 meters
   * [[llInstantMessage]]
   * [[llDialog]]
   * [[llTextBox]]
### Events
* [listen](https://wiki.secondlife.com/wiki/listen)
