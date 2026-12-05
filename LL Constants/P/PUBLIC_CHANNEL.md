# [Constant](constants): [[integer]] PUBLIC_CHANNEL = 0;
Integer constant representing the open local chat channel. Passing this to chat functions ([[llSay]], [[llWhisper]], [[llShout]]) prints text to the publicly heard chat seen by nearby users and objects.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0` |
| Used with | [[listen]], [[llListen]], [[llSay]], [[llShout]], [[llTextBox]], [[llWhisper]] |

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num_detected)
    {
        llSay(PUBLIC_CHANNEL, "Hello there, I'm talking in local chat on channel 0.");
    }
}
```

## See Also
### Functions
* [[llWhisper]]
* [[llSay]]
* [[llShout]]
* [[llRegionSay]]
* [[llRegionSayTo]]
* [[llListen]]
* [[llDialog]]
* [[llTextBox]]
### Events
* [[listen]]
