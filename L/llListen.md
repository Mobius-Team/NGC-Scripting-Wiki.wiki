# [Function](functions): [[integer]] llListen( [[integer]] channel, [[string]] name, [[key]] id, [[string]] msg );
Creates a listener on channel from name and id for msg. Returns an integer listener handle used to control or remove the listener. Empty strings or NULL_KEY filters do not filter on those parameters.

   * [[integer]] **channel** – Chat channel (any 32-bit signed integer value) to listen on. Exact range is -2147483648 to 2147483647.
   * [[string]] **name** – Specific prim name or agent legacy name to filter by (or empty string for no filter).
   * [[key]] **id** – Specific agent or prim UUID to filter by (or NULL_KEY for no filter).
   * [[string]] **msg** – Specific chat message string to filter by (or empty string for no filter).

For the [listen](https://wiki.secondlife.com/wiki/listen) [event](https://wiki.secondlife.com/wiki/event) to be triggered it must first match the criteria set forth by the filters; only when all the criteria have been met is a listen event generated. First the message must have been transmitted on **channel**. If **id** is both a [valid](https://wiki.secondlife.com/wiki/key#valid) key and not a [null](https://wiki.secondlife.com/wiki/key#null_key) key, then the speaker's key must be equivalent to **id**. If **name** is set, then the speaker's legacy name must match **name** exactly (case sensitive). If **msg** is set, then the spoken message must match **msg** exactly (case sensitive).

If **msg**, **name** or **id** are blank (i.e. `""`) they are not used to filter incoming messages.
If **id** is an invalid key or assigned the value [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY), it is considered blank as well.

## Caveats
* On [state](https://wiki.secondlife.com/wiki/state) change or [[script reset|llResetScript]] all listens are removed automatically.
   * A [state](https://wiki.secondlife.com/wiki/state) change can be used as a shortcut to releasing listens.
* Only 65 listens can simultaneously be open in any single script.
   * If this number is exceeded *Script run-time error* and *Too Many Listens* errors occur.
* For some time, the official SL viewer and several third-party viewers can use negative channels from the chat bar directly just as any other non-zero channel. Formerly, the standard SL viewer could only send chat on negative channels through [[llDialog]] or [[llTextBox]] responses, meaning negative channels were best suited for applications that did not require direct avatar chat.
* Be aware that if you mistakenly use an integer literal bigger than the maximum or smaller than the minimum, LSL will treat it as -1, *without* giving any compilation error. This means that all scripts listening to an out-of-range integer will be listening to channel -1 instead, or if the number has a minus sign in front, to channel 1. A safe rule is to never use more than 9 digits. If the channel number comes from a conversion from float (for example from [[llFrand]]), if the float is out of range for an integer, it will be converted to the number -2147483648 regardless of its sign or value.
* Messages sent by script on positive and negative channels are truncated to 1024 bytes. Messages sent by chat on positive channels are truncated to 1023 bytes. Messages sent by chat from negative channels are truncated to 254 bytes, though very long messages may result in a truncated portion followed by one or more messages with parts of the original message.
* Once a [listen](https://wiki.secondlife.com/wiki/listen) is registered its filters cannot be updated, if the listen is registered to [[llGetOwner]], the listen will remain registered to the previous owner upon owner change.
   * [Owner change](https://wiki.secondlife.com/wiki/CHANGED_OWNER) can be detected with the [changed](https://wiki.secondlife.com/wiki/changed) event.
   * To work around this the old listen will need to be closed and a new one opened for the new owner.
* A prim cannot hear/listen to chat it generates. It can, however, hear a linked prim.
   * Chat indirectly generated (as a result of [[llDialog]], [[llTextBox]] or from a [linked prim](https://wiki.secondlife.com/wiki/Link)) can be heard if in range.

## Examples
Trivial example to listen to any chat from the object owner and respond once.

| **Single listen handle** |
| :--- |
| \|
```LSL
//  Says beep to owner the first-time owner says something in main chat
//  and then stops listening

integer listenHandle;

remove_listen_handle()
{
    llListenRemove(listenHandle);
}

default
{
    state_entry()
    {
//      Change the channel number to a positive integer 
//      to listen for '/5 hello' style of chat.

//      target only the owner's chat on channel 0 (PUBLIC_CHANNEL)
        listenHandle = llListen(0, "", llGetOwner(), "");
    }

    listen(integer channel, string name, key id, string message)
    {
//      we filtered to only listen on channel 0
//      to the owner's chat in the llListen call above

        llOwnerSay("beep");

//      stop listening until script is reset
        remove_listen_handle();
    }

    on_rez(integer start_param)
    {
        llResetScript();
    }

    changed(integer change)
    {
        if (change & CHANGED_OWNER)
        {
            llResetScript();
        }
    }
}
```

| **Two listen handles** |
| :--- |
| \|
```LSL
//  Opens two listen handles upon touch_start and
//  stops listening whenever something heard passes either filter

integer listenHandle_a;
integer listenHandle_b;

remove_listen_handles()
{
    llListenRemove(listenHandle_a);
    llListenRemove(listenHandle_b);
}

default
{
    touch_start(integer num_detected)
    {
        key    id   = llDetectedKey(0);
        string name = llDetectedName(0);

        listenHandle_a = llListen(5, "", id, "");
        listenHandle_b = llListen(6, "", NULL_KEY, "");

        llSay(0, "Listening now to '" + name + "' on channel 5.");
        llSay(0, "Listening now to anybody/anything on channel 6.");
    }

    listen(integer channel, string name, key id, string message)
    {
        if (channel == 5)
            llSay(0, name + " said: '/5 " + message + "'");

        if (channel == 6)
            llSay(0, name + " said: '/6 " + message + "'");

        remove_listen_handles();
    }
}
```

## Notes
* Avoid channel zero ([PUBLIC_CHANNEL](https://wiki.secondlife.com/wiki/PUBLIC_CHANNEL)) and set **name** or **id** where possible to avoid lag. `llListen(0, "", NULL_KEY,"")` can be laggy as it listens to all chat from everyone in chat range and so should be avoided.

* In November 2007, [Kelly Linden](https://wiki.secondlife.com/wiki/User:Kelly_Linden) offered [this explanation](https://lists.secondlife.com/pipermail/secondlifescripters/2007-November/001993.html) to help scripters plan listeners more efficiently:
   1. Chat that is said gets added to a history.
   1. A script that is running and has a [listen](https://wiki.secondlife.com/wiki/listen) [event](https://wiki.secondlife.com/wiki/event) will ask the history for a chat message during its slice of run time.
   1. When the script asks the history for a chat message the checks are done in this order:
      * **channel**
      * self chat (prims can't hear themselves)
      * distance/[[RegionSay|llRegionSay]]
      * **id**
      * **name**
      * **msg**
   1. If a **msg** is found then a [listen](https://wiki.secondlife.com/wiki/listen) [event](https://wiki.secondlife.com/wiki/event) is added to the [event](https://wiki.secondlife.com/wiki/event) queue.

The **id**/**name**/**msg** checks only happen at all if those are specified of course.

So, the most efficient communication method is [[llRegionSay]] on a rarely used **channel**.
Nowadays, [[llRegionSayTo]] is to be preferred, where appropriate.
* The integer returned can be assigned to a variable (then called a handle) and used to control the listen via [[llListenRemove]] or [[llListenControl]]. These handles are assigned sequentially starting at `+1` through to `+2,147,483,647`, going beyond which, according to [Simon Linden](https://wiki.secondlife.com/wiki/User:Simon_Linden), will roll the returned integer over to `−2,147,483,648`, when positive incrementation resumes. If an [[llListen]] is repeated with the exact same filters as a currently active listener, then the same handle number is returned. If an [[llListen's|llListen]] filters do not match any currently active listener, then the next handle in sequence is allocated (it will not re-allocate a recently removed handle).
* If you are using multiple listens in one script, each listen can be assigned its own handle with which to control it.
* Scripts can listen to and speak on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL). Script errors generated by the server are broadcast the same distance as [[llSay]], but any chat command can be used to speak on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL).
   * Messages received on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL) in the viewer are hidden unless the message is sent by an object owned by the current user.
   * Users may just see script errors as the hovering 'script error' icon depending on their viewer settings, and in any case will be able to read errors regardless of whether they are errors thrown by the scripting engine or your own debugging messages.

## See Also
### Functions
* [[llListenRemove]] – Removes a listen
   * [[llListenControl]] – Enables/Disables a listen
   * [[llWhisper]] – Sends chat limited to 10 meters
   * [[llSay]] – Sends chat limited to 20 meters
   * [[llShout]] – Sends chat limited to 100 meters
   * [[llRegionSay]] – Sends chat limited current sim
   * [[llRegionSayTo]] – Sends chat region wide to a specific avatar, or their attachments, or to a rezzed object of known UUID
### Events
* [listen](https://wiki.secondlife.com/wiki/listen)
