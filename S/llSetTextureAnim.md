# [Function](functions): llSetTextureAnim( [[integer]] mode, [[integer]] face, [[integer]] sizex, [[integer]] sizey, [[float]] start, [[float]] length, [[float]] rate );
Animates the texture on face of the prim by setting its scale and offset. mode defines options, sizex/sizey define frames, start defines the start frame/angle, length defines duration, and rate defines playback speed.

   * [[integer]] **mode** – Bitfield of texture animation mode flags (ANIM_ON, LOOP, etc.).
   * [[integer]] **face** – Face number or ALL_SIDES.
   * [[integer]] **sizex** – Number of horizontal frames (ignored for ROTATE and SCALE).
   * [[integer]] **sizey** – Number of vertical frames (ignored for ROTATE and SCALE).
   * [[float]] **start** – Start frame number (or radians for ROTATE).
   * [[float]] **length** – Number of frames to display (or radians for ROTATE).
   * [[float]] **rate** – Playback rate in frames per second (or radians/sec for ROTATE, UV coords/sec for SMOOTH). Must not be zero.

### Frames

Frames are sub-rectangles within the texture. A set of frames with 2 horizontal (**sizex**) and 3 vertical (**sizey**) means the overall texture is divided into 3 rows of 2 columns of images, each of which is a frame. llSetTextureAnim will animate across these 6 starting with the top left image and going across and down, optionally repeating. If [SMOOTH](https://wiki.secondlife.com/wiki/SMOOTH) is set, the frames slide smoothly from one to the next across each row but will "jump" from one row to the next, if off, each frame is displayed in turn centered on the face.

Frames are numbered from left to right, top to bottom, starting at 0.

If **rate** is negative, it has the same effect as using the [REVERSE](https://wiki.secondlife.com/wiki/REVERSE) flag.

If **length** is 0, it is considered to be **sizex** \* **sizey** if both are above 0, otherwise 1.

* [ANIM_ON](https://wiki.secondlife.com/wiki/ANIM_ON)
   * 
   * Texture animation is on. This must be set to start the animation, cleared to stop it.
* [LOOP](https://wiki.secondlife.com/wiki/LOOP)
   * 
   * Loop the texture animation.
* [REVERSE](https://wiki.secondlife.com/wiki/REVERSE)
   * 
   * Play animation in reverse direction.
* [PING_PONG](https://wiki.secondlife.com/wiki/PING_PONG)
   * 
   * Play animation going forwards, then backwards.
* [SMOOTH](https://wiki.secondlife.com/wiki/SMOOTH)
   * 
   * Slide in the X direction, instead of playing separate frames.
      * In both [SCALE](https://wiki.secondlife.com/wiki/SCALE) and [ROTATE](https://wiki.secondlife.com/wiki/ROTATE) modes, causes smooth transitions.
* [ROTATE](https://wiki.secondlife.com/wiki/ROTATE)
   * 
   * Animate texture rotation.
      * Does not work with [SCALE](https://wiki.secondlife.com/wiki/SCALE)
* [SCALE](https://wiki.secondlife.com/wiki/SCALE)
   * 
   * Animate the texture scale.
      * Does not work with [ROTATE](https://wiki.secondlife.com/wiki/ROTATE)

## Caveats
* You can only have one texture animation on a prim.
   * Calling llSetTextureAnim more than once on a prim will reset the existing animation.
   * Calling llSetTextureAnim again with exact same values will not reset animation (a small difference in rate will suffice).
* You cannot combine [ROTATE](https://wiki.secondlife.com/wiki/ROTATE) and [SCALE](https://wiki.secondlife.com/wiki/SCALE) flags.
* **sizex** and **sizey** are both limited to a range of 0 to 255.
   * Negative sizes behave as if texture repeats were set to 0, and cannot be used to mirror frames.
* Different animation modes override some of the prim's texture parameters, but others can still be used:
   * Texture offsets are ignored in frame-based and [SMOOTH](https://wiki.secondlife.com/wiki/SMOOTH) scrolling modes.
      * Repeats are ignored if **sizex** and **sizey** are not 0.
      * With either of the sizes set to 0, [SMOOTH](https://wiki.secondlife.com/wiki/SMOOTH) scrolling will use the prim's texture repeats. In frame-based animation, there is no meaningful effect.
   * The texture rotation is ignored in [ROTATE](https://wiki.secondlife.com/wiki/ROTATE) mode.
   * Texture repeats are ignored in [SCALE](https://wiki.secondlife.com/wiki/SCALE) mode.
* An animation using only [SMOOTH](https://wiki.secondlife.com/wiki/SMOOTH) without [LOOP](https://wiki.secondlife.com/wiki/LOOP) behaves poorly, whether scrolling, rotating or scaling. The animation timing is based on the object's time of existence for the viewer, so a non-looped SMOOTH animation may not play at all if the object time is out of bounds for the specified start/end, and attempting to replay it after it has stopped has no effect.
   * Playing a SMOOTH animation backwards may loop even if not told to do so, and will "rewind" the internal timer allowing it to play forwards afterwards, possibly longer than what the parameters specified suggest.
* Selecting and un-selecting a prim with animation will reset animation from beginning.
* While a texture animation is active on any face of a prim, [PRIM_NORMAL](https://wiki.secondlife.com/wiki/PRIM_NORMAL) and [PRIM_SPECULAR](https://wiki.secondlife.com/wiki/PRIM_SPECULAR) are usually forced to have their repeats, rotations and offsets to match the [PRIM_TEXTURE](https://wiki.secondlife.com/wiki/PRIM_TEXTURE) ones, even on faces that are **not** being animated. Non-animated PBR textured faces are unaffected by this limitation.
* As of server version 2025-09-03.17442317385, this prim property is maintained when copying in-world.

## Examples
### Example 1
This slides a texture smoothly, along the horizontal U-axis, and loops it when it gets to the end.

For [Blinn-Phong](https://wiki.secondlife.com/wiki/PBR_Materials#Nomenclature_changes) materials, the texture's rotation for each side affects the apparent motion. So if the texture is rotated 90 degrees by use of the edit box, the texture may not flow in the direction expected.

For PBR materials, the Blinn-Phong texture rotation for each side affects the apparent motion, and any Blinn-Phong transform component (for example the offsets argument of [PRIM_TEXTURE](https://wiki.secondlife.com/wiki/PRIM_TEXTURE)) which is not animated will be applied to the PBR material as well. Thus, a GLTF material without a GLTF texture transform will animate identically to a Blinn-Phong material. If a GLTF texture transform (for example [PRIM_GLTF_BASE_COLOR](https://wiki.secondlife.com/wiki/PRIM_GLTF_BASE_COLOR)) is applied, it will be in addition to the Blinn-Phong transform and texture animation. This allows for more flexibility; however, a more complex GLTF texture transform will not loop as easily.

```LSL
llSetTextureAnim(ANIM_ON | SMOOTH | LOOP , ALL_SIDES, 1, 1, 1.0, 1.0, 1.0);
```
### Example 2
This slides a texture smoothly, along the horizontal U-axis, in the opposite direction.

```LSL
llSetTextureAnim(ANIM_ON | SMOOTH | LOOP , ALL_SIDES, 1, 1, 1.0, 1.0, -1.0);
```
### Example 3
This divides a texture into 64 "cells", 8 across, and 8 down, and flips through them, left to right, top to bottom. This is useful for cell animation.

```LSL
llSetTextureAnim( ANIM_ON | LOOP, ALL_SIDES, 8, 8, 0.0, 64.0, 6.4 );
```
### Example 4
This rotates a texture counter-clockwise at 2 revolutions per second. Change the last value to -2*TWO_PI to rotate clockwise.

```LSL
llSetTextureAnim(ANIM_ON | SMOOTH | ROTATE | LOOP, ALL_SIDES,1,1,0, TWO_PI, 2*TWO_PI);
```
### Example 5
This scales a texture larger and smaller.

```LSL
llSetTextureAnim(ANIM_ON | SMOOTH | SCALE | PING_PONG | LOOP, ALL_SIDES, 1, 1, 1.0, 3.0, 2.0);
```
### Example 6
This turns off all texture animations.

```LSL
llSetTextureAnim(FALSE, ALL_SIDES, 0, 0, 0.0, 0.0, 1.0);
```
### Example 7
This toggles a looping animation to make it stop at a specific frame.

```LSL
integer textureIsBeingAnimated;

default
{
    touch_start(integer num_detected)
    {
        if (textureIsBeingAnimated)
            llSetTextureAnim(ANIM_ON | LOOP, ALL_SIDES, 1, 5, 0.0, 0.0, 1.0);
        else
            llSetTextureAnim(ANIM_ON | SMOOTH, ALL_SIDES, 1, 5, 5.0, 1.0, 1.0);

        // toggle back and forth between TRUE (1) and FALSE (0)
        textureIsBeingAnimated = !textureIsBeingAnimated;
    }
}
```

## Notes
Texture animation is a property of the prim (i.e., you can remove the script that started the animation, and the prim will remember the settings anyway.)

## See Also
### Functions
* [[llSetLinkTextureAnim]]
