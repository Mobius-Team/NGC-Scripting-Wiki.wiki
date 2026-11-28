# [Function](functions): llLoadURL( [[key]] avatar, [[string]] message, [[string]] url );
Shows a dialog box displaying message to the avatar avatar offering to open the specified url. Clicking yes launches the URL in their default web browser.

   * [[key]] **avatar** – UUID of the avatar in the same region.
   * [[string]] **message** – Text message to display in the dialog box.
   * [[string]] **url** – Web URL to open.

The **url** is truncated to 255 characters and **message** is truncated to 254 characters.

The protocol for the **url** must be specified, currently only "https://" and "http://" are supported.

The URL should be  compliant with proper escapes.

## Caveats
   * This function causes the script to sleep for 0.1 seconds.
* This function should not be called from group deeded objects, it will silently fail.
* This function silently fails for an avatar that has muted itself.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num_detected)
    {
        key id = llDetectedKey(0);
        string info = "Visit the Second Life website!";
        
        // must start with either "http://..." or "https://..."
        string url = "http://www.secondlife.com/";
        
        integer avatarInSameRegion = (llGetAgentSize(id) != ZERO_VECTOR); // TRUE or FALSE

        if (avatarInSameRegion)
        {
            llLoadURL(id, info, url);
        }
        else
        {
            // if the agent is not in the same region, send a message instead
            // the viewer will turn the URL clickable
            llInstantMessage(id, info + " " + url);
        }
    }
}
```
