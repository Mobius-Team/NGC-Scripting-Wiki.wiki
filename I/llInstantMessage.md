# [Function](functions): llInstantMessage( [[key]] agent, [[string]] msg );
Sends an instant message containing msg to the agent identified by their key.

   * [[key]] **agent** – UUID of the destination agent.
   * [[string]] **msg** – Text message string to send.

## Caveats
   * This function causes the script to sleep for 2 seconds.
* All [object](https://wiki.secondlife.com/wiki/object) IMs are throttled at a maximum of 2500 per 30mins, per owner, per [region](https://wiki.secondlife.com/wiki/region), in a rolling window. This includes IMs sent after the throttle is in place.
   * Throttled IMs are dropped. for implementation see [[notes|llInstantMessage]] below.
* Messages longer than 1023 bytes will be truncated to 1023 bytes. This can convey 1023 ASCII characters, or fewer if non-ASCII characters are present.

* If the specified user is logged in, **message** will appear in the chat window and will not logged by the InstantMessage logging facility.
* If the specified user is not signed in, the messages will be delivered to their email just like a regular instant message, if the user has enabled email for their account.
   * If messages are sent to the same user by the same object within about 65 seconds, they will be bundled together in a single email.

## Examples
### Example 1
Tell the owner somebody touched the object:

```LSL
default
{
    touch_start( integer total_num )
    {        
        llInstantMessage( llGetOwner(), "Someone touched me" );
    }
}
```
### Example 2
Send an IM to a detected avatar only

```LSL
default
{
    touch_start( integer total_num )
    {
        llInstantMessage( llDetectedKey(0), "Hands Off!");
    }
}
```

## Notes
* [[llRegionSayTo]] may be a better choice if the target is in the same region as the object sending the message, as it has no built-in delay and can communicate directly with objects, as well as with avatars and their attachments.
* Instant Messaging allows communication from an object to an avatar anywhere on the Grid. However, an object cannot receive an Instant Message. 
* Using [[llInstantMessage]] from one or more child scripts will avoid delays in the main script. Child scripts will still be subject to delays, [message queue](https://wiki.secondlife.com/wiki/LSL_Event_Queue) limits, and region throttles.
* Throttling Implementation (Kelly Linden):
   * The throttle is on all IMs from the object owner. It does not disable all IMs in the region, but does disable all IMs from the owner of the object.
   * The throttle is not per object, but per owner. Splitting the spamming object into multiple objects will not help unless owned by different people. This also means that owning multiple almost too spammy objects will cause you to hit the limit.
   * 2500 IMs in 30 minutes will trigger the block.
   * IMs that are blocked continue to count against the throttle. The IM count must drop below 2500 before any IMs will be delivered.
   * The IM count of the previous window is used to approximate the rolling window. If it is 20% into the current window the IM count will be the current count + 80% of the previous count. This allows us to approximate a rolling average, however it has the behavior that a flood of IMs can have an effect on the throttle for double the window length. This is why in practice the throttle behaves more like 5k in 1hr than 2.5k in 30min.

## See Also
### Functions
* [[llOwnerSay]] – Sends chat region wide to owner
   * [[llRegionSay]] – Sends chat region wide
   * [[llRegionSayTo]] – Sends chat region wide to a specific prim/avatar
   * [[llWhisper]] – Sends chat limited to 10 meters
   * [[llSay]] – Sends chat limited to 20 meters
   * [[llShout]] – Sends chat limited to 100 meters
