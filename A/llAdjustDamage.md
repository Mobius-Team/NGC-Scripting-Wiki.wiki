# [Function](functions): llAdjustDamage( [[integer]] number, [[float]] new_damage );
Modifies the amount of damage applied by the current on_damage event after it completes processing, specified by the damage event index number.

   * [[integer]] **number** – Index of the damage event to modify.
   * [[float]] **new_damage** – New damage value to be applied or distributed after on_damage processing.

This function allows a script to modify incoming damage before it is applied to an avatar or distributed by a task.

## Caveats
* Calling this function from any event handler other than [on_damage](https://wiki.secondlife.com/wiki/on_damage) results in an error message being shouted to the debug channel. 
   * Requires the region to [[allow damage adjustment|llGetEnv]] for the on_damage event to run
* Negative indexes are not supported. 
* Indexes that are out of range will silently fail.

## See Also
### Functions
* [[llDetectedDamage]]
### Events
* [on_damage](https://wiki.secondlife.com/wiki/on_damage)
