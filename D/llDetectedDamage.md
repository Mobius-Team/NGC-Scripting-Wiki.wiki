# [Function](functions): [[list]] llDetectedDamage( [[integer]] number );
Returns a list containing pending damage information for the event specified by number, including the current damage, the damage type, and the original damage delivered.

   * [[integer]] **number** – Index of the detection information.

llDetectedDamage returns a list describing a single damage event. This function is only available from within an [on_damage](https://wiki.secondlife.com/wiki/on_damage) handler. If called from another detection event or from a non detection handler, it will return an empty list.

### **damage**

**damage** is the current amount of damage that will be applied after all [on_damage](https://wiki.secondlife.com/wiki/on_damage) events have completed processing.

### **damage_type**

**damage_type** is an integer describing the type of damage that will be applied. This could either reflect one of the DAMAGE_TYPE_* constants, a custom damage type constant or be a repurposed field as it can be set to anything.

### **original_damage**

**original_damage** is the original amount of damage that was specified when the event was triggered. Either through a collision or a call to [[llDamage]].

Returns an empty list if **number** does not relate to a valid damage source or if called from a handler other than [on_damage](https://wiki.secondlife.com/wiki/on_damage)

The list has the following format:

```LSL
[float damage, integer damage_type, float original_damage]
```

## See Also
### Functions
* [[llAdjustDamage]]
### Events
* [on_damage](https://wiki.secondlife.com/wiki/on_damage)
