# [Function](functions): [[string]] llDetectedName( [[integer]] item );
Returns a string representing the name of the detected object or avatar specified by item. Returns an empty string if item is not a valid index.

   * [[integer]] **item** – Index of the detection information.

Returns  if **item** is not valid.

If the item detected is an avatar then the legacy name is returned.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num_detected)
    {
        string name = llDetectedName(0);

        llOwnerSay("Touched by " + name);

       // name is the legacy name, as in "John Doe", or "John Resident" if the avatar has the default last name.
    }
}
```
