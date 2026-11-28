# [Function](functions): [[integer]] llGetFreeMemory();
Returns an integer representing the number of free bytes of memory currently available to the script.

This function's behavior is dependent upon the VM the script is using. [Mono](https://wiki.secondlife.com/wiki/#Mono) is the new VM, [LSO](https://wiki.secondlife.com/wiki/#LSO) is the old VM. The big difference between Mono and LSO is that Mono scripts run faster and can utilize four times more memory.

### Mono

In Mono the value returned is the amount of free memory available to the script prior to garbage collection being run. This means that memory that is awaiting garbage collection counts against the scripts 64KiB allotment. 

In addition to this, Mono does not enforce the memory restrictions as strictly as the LSO VM did. (With LSO it was impossible to exceed the 16KiB memory cap.)

### LSO

In LSO, the value returned by this function is the amount of memory that the Stack can use of the Heap has yet to allocate for itself.

The LSL memory space is divided into four sections: Byte-code, Stack, Free Memory, Heap. Free Memory isn't an allocated block of memory, it's just the space between Stack and Heap. The size of all four sections combined is 16384 bytes (16KiB).

[[string]]s, [[list]]s and [[key]]s are stored in the Heap. Heap pointers (for [[string]]s, [[list]]s & [[key]]s), [[integer]]s, [[float]]s, [[vector]]s and [[rotation]]s are all temporarily stored in the stack as the script executes.

As the script executes the Stack grows and shrinks in size depending upon the complexity of the expressions being executed. Likewise the Heap grows as the script executes but unlike the Stack, it never shrinks in size. When there is no free memory left for Stack or Heap to use they collide and a Stack-Heap Collision error is thrown causing the script to crash.

The Heap can become fragmented and blocks of memory in it can become unusable (due to their size). There is no defragment function but there are scripting techniques that can be used to reduce fragmentation.

## Caveats
* The number of free bytes the Heap can use may be greater but not less.
* "*the number of free bytes of memory the script can use*" means that if a memory limit is set (via [[llSetMemoryLimit]]), this function will report the free space between the script's current memory usage and the defined memory limit, **not** the uncapped memory limit.

## Examples
### Example 1
Calling [[llGetFreeMemory]] can look like this:

```LSL
llOwnerSay((string)llGetFreeMemory() + " bytes of free memory available for allocation.");
```

## Notes
The amount of free memory is updated only at the start of a server frame, meaning the values from this function can fluctuate. To ensure stable values, use a single-frame sleep, e.g. [[llSleep]](0.01) before the call to llGetFreeMemory.

## See Also
### Functions
* [[llGetUsedMemory]]
   * [[llScriptProfiler]] – A more advanced function for analyzing script performance, and can also measure memory usage over time.
   * [[llSetMemoryLimit]] – Define a memory limit (lower than the maximum for the appropriate VM).
### Articles
* [Stack-Heap Collision](https://wiki.secondlife.com/wiki/LSL_Errors#Script_run-time_error:_Stack-Heap_Collision) – [LSL Error](https://wiki.secondlife.com/wiki/LSL_Errors) caused by the script running out of memory.
