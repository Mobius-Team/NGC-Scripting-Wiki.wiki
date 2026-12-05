# [Function](functions): [[float]] llCloud( [[vector]] offset );
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Returns a float representing the cloud density at the prim's position offset by the vector offset.

* [[vector]] **offset** – Offset relative to the prim's position, expressed in local coordinates.

SL features a [cellular automata-based](http://web.archive.org/web/20040703050532/http://secondlife.com/about/technology.php#14) weather system. There are 16x16 square cloud "cells" per [region](https://wiki.secondlife.com/wiki/region).

Returned values are in the range [0.0, 2.0]. Values above 1.0 indicate rain.

## Caveats
* This function is deprecated.
* There are currently no SecondLife clients that render rain.
* The client attempts to render clouds from the cloud algorithm results sent from the server, which is why different clients can see different cloud formations and de-synchronizes cloud view from the server over time. The cloud density data is sent from the server to the client when the region is loaded by the client. This can happen when the region comes into view, during teleport or during login.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num)
    {
        llSay(0,"Cloud density:" + (string)llCloud(ZERO_VECTOR));
    }
}
```

## Notes
Clouds and [[wind|llWind]] are interrelated.

### Client

Clouds are always rendered between about 180-200m absolute height.

### Algorithm

The cloud seed/growth/dissipation algorithm uses a solenoidal vector field, which is a vector field with zero-divergence: ∇ · v = 0

This condition is satisfied whenever v has a vector potential A, because if  then ∇ · v = ∇ · (∇ ⨯ A) = 0

## See Also
### Functions
* [[llWind]]
* [[llGetSunDirection]]
