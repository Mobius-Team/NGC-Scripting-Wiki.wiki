# [Function](functions): llSetLinkGLTFOverrides( [[integer]] link, [[integer]] face, [[list]] params );
Sets or removes individual GLTF override parameters specified by params on face of the linked prim link.

   * [[integer]] **link** – Link number (1 for root, >1 for children) or a LINK_* flag.
   * [[integer]] **face** – Face number or ALL_SIDES.
   * [[list]] **params** – A list of overrides and their corresponding values to set.

## Caveats
* **OVERRIDE_GLTF_BASE_COLOR_FACTOR** and **OVERRIDE_GLTF_BASE_ALPHA** parameters are coupled.  If an override is set for one parameter, then the other is automatically given an override.  The default **OVERRIDE_GLTF_BASE_COLOR_FACTOR** is <1,1,1>, and the default **OVERRIDE_GLTF_BASE_ALPHA** is 1.0.

## Examples
### Example 1
Toggle alpha on\off

```LSL
integer toggle;
default
{
    touch_start(integer num_detected)
    {
        toggle=!toggle;
        llSetLinkGLTFOverrides( LINK_THIS, 0, [
            OVERRIDE_GLTF_BASE_ALPHA_MODE, PRIM_GLTF_ALPHA_MODE_BLEND,
            OVERRIDE_GLTF_BASE_ALPHA, toggle]);
    }
}
```

## See Also
### Functions
* [[llSetPrimitiveParams]] – Sets the parameters for a prim
   * [[llGetPrimitiveParams]] – Gets the parameters set on a prim
