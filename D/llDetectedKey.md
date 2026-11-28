# [Function](functions): [[key]] llDetectedKey( [[integer]] number );
Returns the key (UUID) of the detected object or avatar specified by number, or NULL_KEY if number is not a valid index.

   * [[integer]] **number** – Index of the detection information.

Returns an empty key if **number** does not correspond to a valid sensed object or avatar.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num_detected)
    {
        llSay(0, "touch_start event: key of avatar touching: " + (string) llDetectedKey(0) );
    }
}
```
