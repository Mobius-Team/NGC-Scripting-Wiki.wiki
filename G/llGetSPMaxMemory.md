# [Function](functions): [[integer]] llGetSPMaxMemory();
Returns an integer representing the maximum memory (in bytes) used by the script while the memory profiler was last active (only valid after using PROFILE_SCRIPT_MEMORY).

This function's behavior is dependent upon the VM the script is using. [Mono](https://wiki.secondlife.com/wiki/#Mono) is the new VM, [LSO](https://wiki.secondlife.com/wiki/#LSO) is the old VM. The big difference between between Mono and LSO is that Mono scripts run faster and can utilize four times more memory.

### Mono

During and after a [[llScriptProfiler]] profiling run, llGetSPMaxMemory will return the most memory used during profiling.

### LSO

This function has no effect for scripts not compiled to Mono. It will always return 16384, the fixed LSO memory size.

## Examples
### Example 1
```LSL
// need to run something for the profile to register... 
ScriptRotate()
{
    llTargetOmega(<0.5, 0.7, 0.2>, 0.75, 0.75);
}

default
{
    state_entry()
    {
        llSetMemoryLimit( 5000 ); // set the memory limit
        
        // call up the profiler, execute a method, stop profiler
        llScriptProfiler( PROFILE_SCRIPT_MEMORY );
        ScriptRotate(); 
        llScriptProfiler( PROFILE_NONE );
        
        // display memory usage...
        llSay(0, "Memory used: " + (string)llGetSPMaxMemory() + " bytes, total memory: " + 
            (string)llGetMemoryLimit() + " bytes." );
    }
}

// outputs 
// Object: Memory used: 4448 bytes, total memory: 5000 bytes.
```

## See Also
### Functions
* [[llGetFreeMemory]]
   * [[llGetUsedMemory]]
   * [[llGetMemoryLimit]]
   * [[llSetMemoryLimit]]
