# [Constant](constants): [[integer]] OBJECT_SCRIPT_MEMORY = 11;
Flag used with [[llGetObjectDetails]] to get the allocated script memory (or its upper limit) in bytes for the object or agent. This value is recomputed every 10-20 seconds.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `11` |
| Used with | [[llGetObjectDetails]] |

## Examples
### Example 1
```LSL
// Memory Check
default{
    state_entry(){
     llSetText("Touch to find your\nscript memory usage", <1.0,1.0,1.0>, .8);  
    }
    
    touch_start(integer total_number){
        list details = llGetObjectDetails(llDetectedKey(0), ([OBJECT_SCRIPT_MEMORY]));
        integer memory_used = llList2Integer(details,0) /1024;
        llSay(0, llDetectedName(0)+ " is using " + (string)memory_used +" KB of script memory.");
    }
}
```

## See Also
### Functions
* [[llGetObjectDetails]]
