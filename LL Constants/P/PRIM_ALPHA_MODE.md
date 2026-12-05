# [Constant](constants): [[integer]] PRIM_ALPHA_MODE = 38;
Prim parameter used to set diffuse texture alpha rendering mode attributes. Requires face, alpha_mode ([[PRIM_ALPHA_MODE_BLEND]], _NONE, _MASK, or _EMISSIVE), and alpha_cutoff (used only for _MASK) parameters.

`[ PRIM_ALPHA_MODE, integer face, integer alpha_mode, integer mask_cutoff ]`

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `38` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Examples
### Example 1
```LSL
llSetPrimitiveParams([ PRIM_ALPHA_MODE, ALL_SIDES, PRIM_ALPHA_MODE_NONE, 0 ]);
llSetPrimitiveParams([ PRIM_ALPHA_MODE, ALL_SIDES, PRIM_ALPHA_MODE_MASK, 130 ]);
```

## Notes
* Note that as with [[PRIM_NORMAL]] and [[PRIM_SPECULAR]], setting a custom (i.e. not [[PRIM_ALPHA_MODE_BLEND]]) alpha mode on a prim faces causes the linkset to use the  [new prim accounting system](http://community.secondlife.com/t5/English-Knowledge-Base/Calculating-land-impact/ta-p/974163).
* **mask_cutoff** is not used or stored unless the mode is set to [[PRIM_ALPHA_MODE_MASK]].
* To delete the material from **face**, set the **alpha_mode** to [[PRIM_ALPHA_MODE_BLEND]], in addition to clearing [[PRIM_NORMAL]] and [[PRIM_SPECULAR]]
* If **face** indicates a face that exists but does not contain a material, the [[PRIM_ALPHA_MODE]] return is '[ [[PRIM_ALPHA_MODE_BLEND]], 0 ]'

## See Also
### Functions
* [[llGetPrimitiveParams]]
* [[llGetLinkPrimitiveParams]]
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llSetLinkPrimitiveParamsFast]]
