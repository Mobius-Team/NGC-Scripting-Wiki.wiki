# [Function](functions): llSetScriptState( [[string]] script, [[integer]] running );
Sets the running state of the named script in the prim's inventory. If running is TRUE, the script is enabled; if FALSE, it is disabled.

   * [[string]] **script** – Name of the script in the prim's inventory.
   * [[integer]] **running** – Boolean. If TRUE, enables the script; if FALSE, disables it.

## Caveats
* Cannot be used to restart a script that has encountered a run-time error.
* Cannot be used to start a script that has been added via [[llGiveInventory]].  Scripts sent via [[llRemoteLoadScriptPin]], and which have the running state set FALSE by that command, may be started.
* The script appears to stop when its time slice ends, not sooner. If a script tries to stop itself then some LSL code following the llSetScriptState call may be executed before the script stops.
* If a script is paused by llSetScriptState and is then either re-rezzed, in a region during a restart, or moved into a different region, the script's memory is reset.

## Examples
### Example 1
```LSL
//Stops the Script, at some non-deterministic time later, until invoked with TRUE, in another script
llSetScriptState(llGetScriptName(),FALSE);
// Stall until end of time slice
llSleep(0.1);
```
### Example 2
```LSL
//Starts Another Script
llSetScriptState("somescript",TRUE);
```

## See Also
### Functions
* [[llGetScriptState]]
   * [[llResetOtherScript]]
