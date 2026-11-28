# [Function](functions): llTextBox( [[key]] agent, [[string]] msg, [[integer]] channel );
Opens an input text box dialog displaying msg to the agent. Submitting text chats the input string on channel as if said by the agent. The chat originates at the object's position, but uses the agent's name and UUID, so it can be heard as long as the agent is still in the region.

   * [[key]] **agent** – UUID of the agent in the same region.
   * [[string]] **msg** – Text message to display in the text box.
   * [[integer]] **channel** – Output chat channel (any 32-bit signed integer value) where the input text is chatted.

## Caveats
   * This function causes the script to sleep for 1 second.
* Not supported in official Linden Lab viewers prior to version 2.4, and some [TPVs](https://wiki.secondlife.com/wiki/Third_Party_Viewer_Directory) may not support it. Unsupported viewers will display a dialog box with a single option of "!!llTextBox!!".
* There is no way by script to kill a text box.
* There is no way for the script to detect if the user clicked the small "ignore" button (no chat is generated as a result of pressing this button).
* If the listening prim is out of the 20 meter range of the sending prim when the "Submit" button is pressed, it will not be able to hear the response.
   * This limitation affects attachments too if the wearer moves more than 20 meters from where the listener is located. 
* The textbox input is limited to 250 bytes (characters). This can be a problem for larger text input; if the input can be over 250 characters, you will have to accept it through chat.
* There is an undocumented throttle on llTextBox requests. Exceeding it will shout an error on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL) until the "average" falls.

### message limits

* If it exceeds 7 (Viewer 3) or 8 (Viewer 1) lines a scroll bar will appear.
* **message** must be less than 512 bytes and not empty. Otherwise, it will shout an error on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL). One easy way to create an empty message is to use a line feed, as in 
```LSL
llTextBox(avatar_key," \n",dialog_channel);
```

## Examples
### Example 1
```LSL
integer  gListener;
default
{
    touch_start(integer total_number)
    {
        // See 'discussion' page for more comments on choosing a channel and possible left-open listener
        integer channel = -13572468;
        // "" saves byte-code over NULL_KEY
        gListener = llListen( channel, "", "", "");     
        llTextBox(llDetectedKey(0), "Some info text for the top of the window...", channel);
    }
    listen(integer channel, string name, key id, string message)
    {
        llListenRemove(gListener);
        llSay(0, "You wrote: " + message);
    }
}
```
### Example 2
If the user hits  before clicking the `"Submit"` button, there will be a final carriage return in the message. In the rare event that this could be a problem, it is easily removed:

```LSL
        message = llStringTrim(message,STRING_TRIM);
```

## Notes
Instead of mouse clicking: "Submit", you can use keyboard keys: press  and then

## See Also
### Functions
* [[llDialog]]
   * [[llListen]]
   * [[llSay]]
   * [[llWhisper]]
   * [[llShout]]
   * [[llRegionSay]]
### Events
* [listen](https://wiki.secondlife.com/wiki/listen)
