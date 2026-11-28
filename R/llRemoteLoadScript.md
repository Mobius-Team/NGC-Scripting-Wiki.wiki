# [Function](functions): llRemoteLoadScript( [[key]] target, [[string]] script, [[integer]] running, [[integer]] start_param );
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Deprecated.

   * [[key]] **target** – UUID of the target prim.
   * [[string]] **script** – Name of the script in the prim's inventory.
   * [[integer]] **running** – Boolean. If TRUE, sets the copied script to run immediately; if FALSE, leaves it stopped.
   * [[integer]] **start_param** – Integer start parameter passed to the copied script (readable via [[llGetStartParameter]]).

## Caveats
   * This function causes the script to sleep for 3 seconds.
   * This function is deprecated.
* This function returns an error message and does nothing else.

## See Also
### Functions
* [[llRemoteLoadScriptPin]]
