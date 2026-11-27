# [Function](functions): [[integer]] osConsoleCommand( [[string]] command );
This function allows an LSL script to directly execute a command to opensim's console.   Even if the function is available, only administrators/gods can successfully execute it.

In addition, one can further restrict this function to only certain administrators/gods. See [Threat level](http://opensimulator.org/wiki/Threat_level) for more information on how to do this.

If the script owner does have the necessary permissions to call this function, then they can do anything someone with direct access to the command console could do, such as changing the avatar passwords, deleting sims, changing the terrain, etc.

This command represents the highest security threat of any OSSL function, giving it a threat level of *Severe*. 

Do not use or allow this function unless you are absolutely sure of what you're doing!

|  |  |
| :---: | :---- |
| Threat Level | Severe |
| Permissions | Use of this function is always disabled by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osConsoleCommand Script Exemple
// Author: djphil
//

integer switch;

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osConsoleCommand usage.");
    }
    
    touch_start(integer number)
    {
        string command = "login disable";

        if (switch = !switch)
        {
            command = "login enable";
        }

        integer result = osConsoleCommand(command);

        if (result == TRUE)
        {
            llSay(PUBLIC_CHANNEL, "Command \"" + command + "\" executed with success ...");
        }

        else
        {
            llSay(PUBLIC_CHANNEL, "Command \"" + command + "\" executed without success ...");
        }
    }
}
```
This would issue a Login Disable command on the console to prevent logins.

---
