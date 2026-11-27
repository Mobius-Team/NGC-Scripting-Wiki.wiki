# [Function](functions): osSetOwnerSpeed( [[float]] SpeedModifier );
Implemented september 28, 2018 by Bill Blight in GIT# [6d9de1](http://opensimulator.org/viewgit/?a=commit&p=opensim&h=6d9de17d77d20e078b0e7c7546ac3ec047d334e8) & [881268](http://opensimulator.org/viewgit/?a=commit&p=opensim&h=8812684355de043d7630e327e6180fda4e5271b9) and MANTIS# [8383](http://opensimulator.org/mantis/view.php?id=8383)

This allows for users to speed themselves up. It multiplies the running, walking, rotating and flying of the avatar.

The default value for **SpeedModifier** is 1.0 and the maximum value is 4.0.

To be precise, it affects physical velocity. If you specify too large or too small number for **SpeedModifier**, the target will be unmovable, showing the following message in the region console:

*[PHYSICS]: Got a NaN velocity from Scene in a Character*

### See Also

* [[osSetSpeed]]
* [[osSetOwnerSpeed]]

|  |  |
| :---: | :---- |
| Threat Level | Moderate |
| Permissions | `${OSSL\|osslParcelO}ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osSetOwnerSpeed Script Example
// Author: djphil
//
 
integer switch;
 
default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osSetOwnerSpeed usage.");
    }
 
    touch_start(integer number) 
    {
        if (llDetectedKey(0) == llGetOwnerKey(llGetKey()))
        {
            if (switch = !switch)
            {
                osSetOwnerSpeed(2.0);
                llOwnerSay("Your speed in now multiplied by 2.0");
            }
     
            else
            {
                osSetOwnerSpeed(1.0);
                llOwnerSay("Your speed in now multiplied by 1.0, the default value");
            }
        }

        else
        {
            llSay(PUBLIC_CHANNEL, "Sorry, you are not the owner of this object.");
        }
    }
}
```

## See Also
### Functions
   * [[osSetSpeed]]

---
