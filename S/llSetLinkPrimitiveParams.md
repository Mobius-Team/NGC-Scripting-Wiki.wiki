# [Function](functions): llSetLinkPrimitiveParams( [[integer]] link, [[list]] rules );
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Deprecated (use [[llSetLinkPrimitiveParamsFast]] instead). Sets primitive parameters for the linked prim link according to rules.

   * [[integer]] **link** – Link number (1 for root, >1 for children) or a LINK_* flag.
   * [[list]] **rules** – A list of PRIM_* rules and data to apply.

## Caveats
   * This function causes the script to sleep for 0.2 seconds.
   * This function is deprecated; use [[llSetLinkPrimitiveParamsFast]] instead.
* [PRIM_SIZE](https://wiki.secondlife.com/wiki/PRIM_SIZE) has similar constraints to [[llSetScale]] and fails silently on physical prims/links. One workaround is to set items to non-physical before changing their size, then changing them back to physical; this can be accomplished in a single [[llSetLinkPrimitiveParamsFast]] command using [PRIM_LINK_TARGET](https://wiki.secondlife.com/wiki/PRIM_LINK_TARGET).
* [PRIM_PHANTOM](https://wiki.secondlife.com/wiki/PRIM_PHANTOM), [PRIM_PHYSICS](https://wiki.secondlife.com/wiki/PRIM_PHYSICS) and [PRIM_TEMP_ON_REZ](https://wiki.secondlife.com/wiki/PRIM_TEMP_ON_REZ) applies to the entire object ([linkset](https://wiki.secondlife.com/wiki/Link#Link_Set)).
* Values may drift, become truncated or be range-limited. Some limits are applied by the client during deserialization and before rendering, others are applied by the simulator before storing the values.
   * When testing [[vector]]s and [[rotation]]s use [[llVecDist]] and [[llAngleBetween]] (respectively) to perform fuzzy tests.
* [PRIM_LINK_TARGET](https://wiki.secondlife.com/wiki/PRIM_LINK_TARGET) is a special parameter which can be inserted to perform actions on multiple prims on the [linkset](https://wiki.secondlife.com/wiki/Link#Link_Set) with one call.
* Scripts written before September 2004 that use [PRIM_TYPE](https://wiki.secondlife.com/wiki/PRIM_TYPE) depend on PRIM_TYPE to have the value 1; if these scripts are recompiled, the new value of PRIM_TYPE will be used, causing errors at runtime.
   * To fix this, replace the PRIM_TYPE flag with the value 1 or update to the newer PRIM_TYPE syntax.
* [PRIM_ROTATION](https://wiki.secondlife.com/wiki/PRIM_ROTATION) is bugged in child prims. See [[Useful Snippets|llSetPrimitiveParams]] for a workaround, or the linked SVC-93 issue below.
* This function will return an error if given data of the wrong type. This is problematic when providing data from user input or notecard. To remedy this, see [List Cast](https://wiki.secondlife.com/wiki/list_cast) function.
* Applying an operation to [LINK_SET](https://wiki.secondlife.com/wiki/LINK_SET) will apply it first to the root prim, then to each child prim.
* The sim will clamp attributes before storing them.
* The client will clamp attributes before rendering.
* **Some prim properties are reset** by this function
   * A flexible prim will become not flexible
   * A sliced prim will become unsliced
  In order to preserve properties they must be saved and explicitly set in the function call
When wanting to change the alpha value of a face, please consider using [[llSetLinkAlpha]](integer link, float alpha, integer face); instead of [[llSetLinkPrimitiveParamsFast]](integer link, [ [PRIM_COLOR](https://wiki.secondlife.com/wiki/PRIM_COLOR), integer face, vector color, float alpha ]);, that way you don't have to mess with the color settings. Also don't expect [[llSetLinkPrimitiveParamsFast]] being faster than [[llSetText]] when setting a float text property within a loop like at "% loading" status bars. Measurements showed llSetText being 3-4 times faster. That also might applies for similar functions.
* Attempting to change [PRIM_TYPE](https://wiki.secondlife.com/wiki/PRIM_TYPE) of a [mesh](https://wiki.secondlife.com/wiki/mesh) object has no effect.
   * Keeping the PRIM_TYPE as [PRIM_TYPE_SCULPT](https://wiki.secondlife.com/wiki/PRIM_TYPE_SCULPT) and trying to set a different sculpt map or sculpt flags on a mesh also does nothing. Additionally, a script residing inside a mesh type prim cannot change the sculpt parameters of *any* prim in the linkset.
* The caveats described at [[|llSetClickAction|llSetClickAction]] all apply to [PRIM_CLICK_ACTION](https://wiki.secondlife.com/wiki/PRIM_CLICK_ACTION).

## Examples
A simple script to light up a prim in a [linkset](https://wiki.secondlife.com/wiki/Link#Link_Set) when touched, and unlight the others using llSetLinkPrimitiveParams, when script is installed in the root prim of the linkset.

```LSL
// Turn all prims off and the one touched turn on

default
{
    touch_start(integer num_detected)
    {
        llSetLinkPrimitiveParamsFast(LINK_SET, [
                PRIM_FULLBRIGHT, ALL_SIDES, FALSE,
            PRIM_LINK_TARGET, llDetectedLinkNumber(0),
                PRIM_FULLBRIGHT, ALL_SIDES, TRUE]);
    }
}
```

A simple script which moves all child prims .25m forward on the root's Z axis, when touched.

```LSL
default
{
    touch_start(integer total_number)
    {
        integer numberOfPrims = llGetNumberOfPrims();

        if (numberOfPrims < 2) return;

        vector  link_pos;
        list    params;

        integer link = 2;// start with first child prim
        do
        {
//          get a child prim's local position (i.e, relative to the root prim)
            link_pos = llList2Vector(llGetLinkPrimitiveParams(link, [PRIM_POS_LOCAL]), 0);

            link_pos.z += 0.25;// relative to root's local z-axis !!!

            params += [PRIM_LINK_TARGET, link,
                            PRIM_POS_LOCAL, link_pos];
        }
        while (++link <= numberOfPrims);

        if (!llGetListLength(params)) return;

//      the params list starts with a PRIM_LINK_TARGET (a hack so we can start
//      with the first child prim), so it doesn't really matter which number you
//      put as first parameter in this function call
        llSetLinkPrimitiveParamsFast(2, params);
    }
}
```

You can use one function call instead of two when making use of [PRIM_LINK_TARGET](https://wiki.secondlife.com/wiki/PRIM_LINK_TARGET).

**Preferred method using [PRIM_LINK_TARGET](https://wiki.secondlife.com/wiki/PRIM_LINK_TARGET)**

```LSL
//  color the root prim red and the first linked-prim green

default
{
    touch_start(integer num_detected)
    {
        llSetLinkPrimitiveParamsFast(LINK_ROOT, [
                PRIM_COLOR, ALL_SIDES, <1.0, 0.0, 0.0>, 1.0,
            PRIM_LINK_TARGET, 2,
                PRIM_COLOR, ALL_SIDES, <0.0, 1.0, 0.0>, 1.0]);
    }
}
```

**Second method does the same effect-wise.**

```LSL
//  color the root prim red and the first linked-prim green

default
{
    touch_start(integer num_detected)
    {
        llSetLinkPrimitiveParamsFast(LINK_ROOT, [
                PRIM_COLOR, ALL_SIDES, <1.0, 0.0, 0.0>, 1.0]);
        llSetLinkPrimitiveParamsFast(2, [
                PRIM_COLOR, ALL_SIDES, <0.0, 1.0, 0.0>, 1.0]);
    }
}
```

**Combining function calls**

```LSL
// Combined function calls

default
{
    touch_start(integer num_detected)
    {
        // color prim faces, set texture and set fullbright
        llSetPrimitiveParams([
            PRIM_COLOR, ALL_SIDES, ZERO_VECTOR, 1.0,
            PRIM_COLOR, 3, <1.0, 1.0, 1.0>, 1.0,
            PRIM_TEXTURE, 3, "4d304955-2b01-c6c6-f545-c1ae1e618288", <1.0, 1.0, 0.0>, ZERO_VECTOR, 0.0,
            PRIM_FULLBRIGHT, 3, TRUE]);
    }
}
```

**Combining function calls**

```LSL
// Single function calls

default
{
    touch_start(integer num_detected)
    {
        // color prim faces
        llSetPrimitiveParams([
            PRIM_COLOR, ALL_SIDES, ZERO_VECTOR, 1,
            PRIM_COLOR, 3, <1.0, 1.0, 1.0>, 1.0]);

        // set texture
        llSetPrimitiveParams([
            PRIM_TEXTURE, 3, "4d304955-2b01-c6c6-f545-c1ae1e618288", <1.0, 1.0, 0.0>, ZERO_VECTOR, 0.0]);

        // set fullbright
        llSetPrimitiveParams([
            PRIM_FULLBRIGHT, 3, TRUE]);
    }
}
```

```LSL
// And if you want to place it above your bed, to make you sleep well, and the coords
// of that place are, for example, <x, y, z>
llSetPrimitiveParams([
    PRIM_COLOR, ALL_SIDES, ZERO_VECTOR, 1.0,
    PRIM_COLOR, 3, <1.0,1.0,1.0>, 1.0,
    PRIM_TEXTURE, 3, "4d304955-2b01-c6c6-f545-c1ae1e618288", <1.0, 1.0, 0.0>, ZERO_VECTOR,0.0,
    PRIM_FULLBRIGHT, 3, TRUE,
    PRIM_POSITION, <x, y, z>]);

// You can set the texture of several sides at once, with no time penalty,
// just by repeating the param for that:
llSetPrimitiveParams([
    PRIM_TEXTURE, 3, "4d304955-2b01-c6c6-f545-c1ae1e618288", <1.0, 1.0, 0.0>, ZERO_VECTOR, 0.0,
    PRIM_TEXTURE, 4, "4d304955-2b01-c6c6-f545-c1ae1e618288", <1.0, 1.0, 0.0>, ZERO_VECTOR, 0.0]);
```

### Top-size (taper)

```LSL
default
{
    state_entry()
    {
        vector scale = llGetScale();
        float  X     = scale.x;
        float  Y     = scale.y;

        llSetPrimitiveParams([
            PRIM_SIZE, <X, Y, 0.1>, // keep the prim thin
            PRIM_TYPE, PRIM_TYPE_BOX, 0, <0.0,1.0,0.0>, 0.0, ZERO_VECTOR,
                <1.0 - (0.4 / X), 1.0 - (0.4 / Y), 0.0>, ZERO_VECTOR]);
        // We used the equation "answer = 1 - desired_taper"

        // The proportions of the top-size (taper) will be maintained (as close as possible)
        // whenever the prim is resized. The proportion above will produce a reasonably
        // pleasing picture frame kinda thing.
    }

    changed(integer change)
    {
        if(change & CHANGED_SCALE)
        {
            llResetScript();
        }
    }
}
```

## Notes
The old PRIM_TYPE interface (labeled PRIM_TYPE_LEGACY), while technically retired, can still be used.

### [PRIM_POSITION](https://wiki.secondlife.com/wiki/PRIM_POSITION)

```LSL
//-- PRIM_ROTATION workaround for child prims (works in unattached objects only)
llSetLinkPrimitiveParamsFast(linknumber, [
    PRIM_ROT_LOCAL, rot*llGetRootRotation()]);

//-- PRIM_ROTATION workaround for child prims (works in linked objects only)
llSetLinkPrimitiveParamsFast(linknumber, [
    PRIM_ROT_LOCAL, rot*llList2Rot(llGetLinkPrimitiveParams(LINK_ROOT, [PRIM_ROT_LOCAL]), 0)]);

//-- PRIM_ROTATION workaround for child prims (works in all scenarios)
llSetLinkPrimitiveParamsFast(linknumber, [
    PRIM_ROT_LOCAL, rot*llList2Rot(llGetLinkPrimitiveParams(!!llGetLinkNumber(), [PRIM_ROT_LOCAL]), 0)]);
```

## See Also
### Functions
* [[llGetPrimitiveParams]] – Get many primitive parameters
   * [[llSetLinkPrimitiveParams]] – Set parameters on other prims in linkset
   * [[llGetLinkPrimitiveParams]] – Get many primitive parameters of other prims in likset
   * [[llSetLinkPrimitiveParamsFast]] – Set parameters on other prims in linkset without sleep
   * [[llSetAlpha]] – Simpler way to set alpha (transparency) without (re-)setting color.
   * [[llSetTexture]] – Simpler way to set texture
   * [[llSetColor]] – Simpler way to set color
   * [[llSetScale]] – Simpler way to set scale
   * [[llSetStatus]] – Simpler way to set physics and phantom
### Articles
* [Internal Textures](https://wiki.secondlife.com/wiki/Internal_Textures)
