# [Function](functions): llApplyRotationalImpulse( [[vector]] force, [[integer]] is_local );
Applies a rotational impulse (force) to a physical object. If local is TRUE, the rotational impulse is applied in local coordinates; otherwise, it is applied in global region coordinates.

   * [[vector]] **force** – Rotational impulse vector to apply.
   * [[integer]] **is_local** – Boolean. If TRUE, the force is treated as a local directional vector; if FALSE, it is treated as a global region vector.

## Caveats
* It does **not** work on attachments.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llApplyRotationalImpulse(<0,5,0>,TRUE); //Rotates object.
    }
}
```

## See Also
### Functions
* [[llApplyImpulse]]
   * [[llSetAngularVelocity]]
