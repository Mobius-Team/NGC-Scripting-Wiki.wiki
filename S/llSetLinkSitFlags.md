# [Function](functions): llSetLinkSitFlags( [[integer]] link, [[integer]] flags );
Sets the sit target flags for the linked prim link inside the linkset.

   * [[integer]] **link** – Link number (1 for root, >1 for children) or a LINK_* flag.
   * [[integer]] **flags** – A bitfield of sit flags (SIT_FLAG_*) to apply.

Sets the sit flags for the sit target in the link.  Sit flags only apply when a sit target is present in the link.

## Caveats
* [SIT_FLAG_NO_COLLIDE](https://wiki.secondlife.com/wiki/SIT_FLAG_NO_COLLIDE) is applied at the time of sitting.  Updating this flag will not change the collision behavior of an agent that was previously seated on the sit target.
