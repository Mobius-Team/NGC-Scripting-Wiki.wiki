# [Function](functions): [[string]] osSetDynamicTextureURLBlend( [[string]] dynamicID, [[string]] contentType, [[string]] url, [[string]] extraParams, [[integer]] timer, [[integer]] alpha );
**Parameters**

* **dynamicID**
   * UUID of already existing dynamic texture. Intended to accept UUID from a previous call to OsSetDynamicTextureXXXX functions in order to provide modification of an existing dynamic texture
   * *Remarks:* NOT IMPLEMENTED
* **contentType**
   * specifies the type of the **data** parameter.
      * The following values are allowed:
      * image
* **url**
   * the url of the source image
* **extraParams**
   * additional optional parameters in the following format: [param]:[value],[param]:[value]
      * Multiple parameters are separated by commas. The following ones are supported:
      * width - width of the dynamic texture in pixels (example:  width:256)
      * height - height of the dynamic texture in pixels (example:  height:256)
      * alpha - alpha (transparency) component of the dynamic texture. Values are from 0-clear to 255-solid (example: alpha:255)
      * bgcolor - specifies the background color of the texture (example:   bgcolor:Red)
      * altdatadelim - specifies a delimiter between the draw commands contained in the **data** parameter.
      * setalpha - integer value is treated like specifying alpha component
      * lossless - true or false, default false
* **timer**
   * specify a time interval to update the texture
   * *Remarks:* NOT IMPLEMENTED
* **alpha**
   * transparency of the dynamic texture to blend. Values are from 0-clear to 255-solid (example: alpha:255)

**Notes:**

**lossless** parameter added on version 0.9.1.1, Nov 4th 2019. Old versions did as true, but that should one be used if needed

|  |  |
| :---: | :---- |
| Threat Level | VeryHigh |
| Permissions | `ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
// ----------------------------------------------------------------
// Example of osSetDynamicTextureURLBlend
//
// ExtraParams Values:
//    width - width of the dynamic texture in pixels (example: width:256) 
//    height - height of the dynamic texture in pixels (example: height:256) 
//    alpha - alpha (transparency) component of the dynamic texture. Values are from 0-clear to 255-solid.
//    bgcolour - specifies the background color of the texture (example: bgcolour:Red) 
//    setalpha 
//    integer value - any integer value is treated like specifing alpha component 
//
default
{
    state_entry()
    {
        llSay(0,"Touch to see osSetDynamicTextureURLBlend used to render Web Based Image/Texture on a prim");
    }
    
    touch_start(integer total_num)
    {
        string sDynamicID = "";                          // not implemented yet
        string sContentType = "image";                   // vector = text/lines,etc.  image = texture only
        string sURL = "http://www.goes.noaa.gov/FULLDISK/GEVS.JPG"; // URL for WebImage (Earth Shown)
        string sExtraParams = "width:256,height:256";    // optional parameters in the following format: [param]:[value],[param]:[value]
        integer iTimer = 0;                              // timer is not implemented yet, leave @ 0
        integer iAlpha = 255;                            // 0 = 100% Alpha, 255 = 100% Solid
        // Set the prepared texture info to a string
        string sTexture = osSetDynamicTextureURLBlend( sDynamicID, sContentType, sURL, sExtraParams, iTimer, iAlpha);
        if (llStringLength(sTexture)>0) 
        {
            llSay(0,"URL of Texture = "+sURL);
            llSetTexture(sTexture, ALL_SIDES);
        }
    }
}
```

---
