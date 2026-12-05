# [Constant](constants): [[integer]] OBJECT_SCRIPT_TIME = 12;
Flag used with [[llGetObjectDetails]] to get the average script CPU time (in seconds) used per frame. Reports a 30-minute average, or the average since entering the region if present for less than 30 minutes.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `12` |
| Used with | [[llGetObjectDetails]] |

## Examples
### Example 1
```LSL
// Avatar CPU time check
default{
    state_entry(){
     llSetText("Touch to find your\nscript cpu usage", <1.0,1.0,1.0>, .8);  
    }
    
    touch_start(integer total_number){
        list details = llGetObjectDetails(llDetectedKey(0), ([OBJECT_SCRIPT_TIME]));
        integer script_time = (integer)(llList2Float(details,0) * 1e6);
        llSay(0, llDetectedName(0)+ " is using " + (string)script_time +" µs of script time, on average.");
    }
}
```

## See Also
### Functions
* [[llGetObjectDetails]]
