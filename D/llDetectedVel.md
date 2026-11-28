# [Function](functions): [[vector]] llDetectedVel( [[integer]] number );
Returns the vector velocity of the detected object or avatar specified by number, or \<0.0, 0.0, 0.0> if number is not a valid offset index.

   * [[integer]] **number** – Index of the detection information.

Returns <0.0, 0.0, 0.0> if **number** is not valid sensed object or avatar.

## Examples
### Example 1
```LSL
//Tells the name and velocity of all near-by avatars.
default 
{
    state_entry() 
    {
        // Scan once for avatars within a 96 metre radius sphere
        llSensor("", "", AGENT, 96, PI);
    }
    sensor(integer num) 
    {
        // num will initially be 1 or more. When num is 1, the index of the detected avatar will be zero       
        while(num--) 
        {
            llOwnerSay(llDetectedName(num) + " is moving at " + (string)llVecMag(llDetectedVel(num)) + " m/s.");
        }
    }
}
```
