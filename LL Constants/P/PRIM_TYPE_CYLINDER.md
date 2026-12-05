# [Constant](constants): [[integer]] PRIM_TYPE_CYLINDER = 1;
Shape parameter for [[PRIM_TYPE]] used to define the prim as a cylinder and configure its shape properties.

`[ PRIM_TYPE_CYLINDER, integer hole_shape, vector cut, float hollow, vector twist, vector top_size, vector top_shear ]`

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `1` |

## Examples
### Example 1
```LSL
llSetPrimitiveParams([PRIM_TYPE, 
                        PRIM_TYPE_CYLINDER, 
                            PRIM_HOLE_DEFAULT,  // hole_shape
                            <0.00, 1.0, 0.0>,   // cut
                            0.0,                // hollow
                            <0.0, 0.0, 0.0>,    // twist
                            <1.0, 1.0, 0.0>,    // top_size
                            <0.0, 0.0, 0.0>     // top_Shear
                      ]);
```

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
### Events
* [[changed]]
