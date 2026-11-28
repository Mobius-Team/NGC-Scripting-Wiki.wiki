# [Function](functions): [[vector]] llLinear2sRGB( [[vector]] color );
Returns a sRGB colorspace vector converted from the linear RGB colorspace argument.

   * [[vector]] **color** – Color vector in the linear RGB space to convert.

Lights in Second Life are specified in LSL as linear red, green blue values in the range (0.0, 1.0). Internally light calculations are performed in the sRGB colorspace.  

The sRGB (Standard Red Green Blue) colorspace is defined in [IEC 61966-2-1:1999](https://www.color.org/srgb04.xalter) and was developed as a joint project between Microsoft and HP.

This calculation is known as an Inverse Electro-Optical Transfer Function (IEOTF).

## Caveats
* The name of this function is actually a misnomer as LSL color is actually in [Rec.709](https://www.color.org/chardata/rgb/BT709.xalter) space, not [sRGB](https://www.color.org/chardata/rgb/srgb.xalter) space. While they are very similar, the gamma value for sRGB is approx. 2.2, whereas the gamma value for Rec.709 is approx. 2.4.
* Scripting for PBR-enabled viewers: If you enter color vectors manually, using the viewer's color picker, enter them as sRGB values. The color picker automatically converts them internally to Linear RGB, so someone using a PBR-enabled viewer will see them correctly. When you apply color vectors directly with a script, however, you must apply sRGB to Blinn-Phong textured faces and Linear RGB to PBR materials.

## See Also
### Functions
* [[llsRGB2Linear]] – To convert from sRGB to the Linear colorspace. (EOTF)
