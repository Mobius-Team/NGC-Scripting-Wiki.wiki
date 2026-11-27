# [Function](functions): [[key]] osSetDynamicTextureDataFace( [[string]] dynamicID, [[string]] contentType, [[string]] data, [[string]] extraParams, [[integer]] timer, [[integer]] face );
...

**Parameters**

* **dynamicID**
   * UUID of already existing dynamic texture. Intended to accept UUID from a previous call to OsSetDynamicTextureXXXX functions in order to provide modification of an existing dynamic texture
   * *Remarks:* NOT IMPLEMENTED
* **contentType**
   * specifies the type of the **data** parameter.
      * The following values are allowed:
      * vector - the **data** parameter contains a list of drawing instructions. See [Drawing commands](http://opensimulator.org/wiki/Drawing_commands) for details
* **data**
   * Contains a series of drawing instructions. See [Drawing commands](http://opensimulator.org/wiki/Drawing_commands) for details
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
* **face**
   * the face of the prim to display on

**Notes:**

The **dynamicID** parameter is not yet implemented. The value passed will be ignored.

The **timer** parameter is not yet implemented. The value passed will be ignored. Instead, you can use a timer event and recall the function to get the same effect.

**lossless** parameter added on version 0.9.1.1, Nov 4th 2019. Old versions did as true, but that should one be used if needed

This function was added in 0.9.0.1

### See Also

* [[osSetDynamicTextureURL]]
* [[osSetDynamicTextureURLBlend]]
* [[osSetDynamicTextureURLBlendFace]]
* [[osSetDynamicTextureDataBlend]]
* [[osSetDynamicTextureDataBlendFace]]

|  |  |
| :---: | :---- |
| Threat Level | VeryLow |
| Permissions | `${OSSL\|osslParcelOG}ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
// Example of osSetDynamicTextureDataFace
 
default
{
    state_entry()
    {
        string CommandList;
        CommandList = osSetFontName(CommandList, "Courier New");
        CommandList = osSetFontSize(CommandList, 14);
        CommandList = osMovePen(CommandList, 20, 20); 
        CommandList = osDrawText(CommandList, "A dynamic texture!");
        osSetDynamicTextureDataFace("", "vector", CommandList, "width:512,height:512", 0, 0);
    }
}
```

## See Also
### Functions
   * [[osSetDynamicTextureURL]]
   * [[osSetDynamicTextureURLBlend]]
   * [[osSetDynamicTextureURLBlendFace]]
   * [[osSetDynamicTextureDataBlend]]
   * [[osSetDynamicTextureDataBlendFace]]

---
