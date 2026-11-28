# [Function](functions): [[key]] llAvatarOnSitTarget();
Returns the UUID of the avatar seated on the prim's sit target (defined via [[llSitTarget]]), or NULL_KEY if no avatar is sitting there or the prim lacks a sit target.

If the prim lacks a [[sit target|llSitTarget]] or there is no avatar sitting on the prim, then  is returned.

## Caveats
* A prim does not have a sit target unless [[llSitTarget]] has been called with a **nonzero** vector as the first argument.
* If the prim lacks a sit target or the avatar is seated upon a different prim, the only way to determine how many and which avatars are seated upon the object is to scan the link set (for an example of this, see [[llGetNumberOfPrims]]).

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        // set sit target, otherwise this will not work 
        llSitTarget(<0.0, 0.0, 0.1>, ZERO_ROTATION);
    }

    changed(integer change)
    {
        if (change & CHANGED_LINK)
        { 
            key av = llAvatarOnSitTarget();
            if (av) // evaluated as true if key is valid and not NULL_KEY
            {
                llSay(0, "Hello " + llKey2Name(av) + ", thank you for sitting down");
            }
        }
    }
}
```

## Notes
The position of an avatar on a sit target can be determined with the use of [[llGetObjectDetails]] (see [[llSitTarget]] for an example).

```LSL
//Gets the link number of a seated avatar
integer GetAgentLinkNumber(key avatar)
{
    integer link_num = llGetNumberOfPrims();
    while (link_num > 1) // Check only child prims.
    {
        if (llGetLinkKey(link_num) == avatar) // If it is the avatar we want
        {
            return link_num; // then return the link number
        }
        --link_num; // else go on with next child.
    }
    // Avatar wasn't found
    return FALSE; // 0 (zero) for easy testing.
}
```

```LSL
//It's sometimes useful to use a state change
//useful when the prim is linked to an other prim
//and useful with a dialog box
default
{
    state_entry()  
    {
        //"Sit target is a prim property."
        llSitTarget(<0.0, 0.0, 0.1>, ZERO_ROTATION);
    }
    
    changed(integer change)
    {
        if (change & CHANGED_LINK)
        { 
            key av_sit = llAvatarOnSitTarget();
            if (av_sit) 
            {
                //Someone is on the sit target.
                state sitting;
            }
        }
    }
}

state sitting
{
    state_entry()
    {
        //Open a dialog box when an avatar is sitting on the prim
        key av_menu = llAvatarOnSitTarget();
        llListen(-99, "", av_menu, "Yes");
        llDialog(av_menu, "\nDo you like this example?", ["Yes", "No" ] , -99);
    }
    
    changed(integer change)
    {
        if (change & CHANGED_LINK)
        { 
            key av_unsit = llAvatarOnSitTarget();
            if (av_unsit == NULL_KEY) 
            {
                //No one is on the sit target.
                //"On state change all listens are removed automatically."
                state default;
            }
        }
    }

    listen(integer channel, string name, key id, string message)
    {
        // If the user clicked the "Yes" button
        llWhisper(0, "Thank you");
    }
}
```

## See Also
### Functions
* [[llAvatarOnLinkSitTarget]]
   * [[llSitTarget]]
   * [[llLinkSitTarget]]
   * [[llGetLinkKey]]
### Events
* [changed](https://wiki.secondlife.com/wiki/changed)
### Articles
* [CHANGED_LINK](https://wiki.secondlife.com/wiki/CHANGED_LINK)
