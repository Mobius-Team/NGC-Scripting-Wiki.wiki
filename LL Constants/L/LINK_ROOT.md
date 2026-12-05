# [Constant](constants): [[integer]] LINK_ROOT = 1;
Targets the root prim in the linkset.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `1` |
| Used with | [[llAvatarOnLinkSitTarget]], [[llBreakLink]], [[llClearLinkMedia]], [[llGetLinkKey]], [[llGetLinkMedia]], [[llGetLinkName]], [[llGetLinkNumberOfSides]], [[llGetLinkPrimitiveParams]], [[llGetLinkSitFlags]], [[llGetObjectLinkKey]], [[llIsLinkGLTFMaterial]], [[llLinkAdjustSoundVolume]], [[llLinkParticleSystem]], [[llLinkPlaySound]], [[llLinkSetSoundQueueing]], [[llLinkSetSoundRadius]], [[llLinkSitTarget]], [[llLinkStopSound]], [[llMessageLinked]], [[llSetLinkAlpha]], [[llSetLinkCamera]], [[llSetLinkColor]], [[llSetLinkGLTFOverrides]], [[llSetLinkMedia]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetLinkRenderMaterial]], [[llSetLinkSitFlags]], [[llSetLinkTexture]], [[llSetLinkTextureAnim]], [[llSitOnLink]] |

## Caveats
* In a single prim object LINK_ROOT will not refer to the root prim!
   * If your script needs to work in single and multiprim objects, instead of `LINK_ROOT`, use either `(llGetLinkNumber() != 0)` or `(!!llGetLinkNumber())`
   * Alternatively, [[LINK_THIS]] works in both single-prim and multiprim objects, assuming the script is inside the root prim and only needs to refer to itself.

## See Also
### Functions
* [[llBreakLink]]
* [[llGetLinkKey]]
* [[llGetLinkName]]
* [[llMessageLinked]]
* [[llSetLinkAlpha]]
* [[llSetLinkColor]]
* [[llSetLinkPrimitiveParams]]
* [[llSetLinkPrimitiveParamsFast]]
### Events
* [[link_message]]
### Constants
* [[LINK_ALL_CHILDREN]]
* [[LINK_ALL_OTHERS]]
* [[LINK_SET]]
* [[LINK_THIS]]
