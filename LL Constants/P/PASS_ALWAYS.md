# [Constant](constants): [[integer]] PASS_ALWAYS = 1;
Used with event-passing functions (e.g., [[llPassTouches]], [[llPassCollisions]]) to ensure events are always passed from the child prim to the root prim, regardless of whether they are handled by child script handlers.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `1` |
| Used with | [[llPassCollisions]], [[llPassTouches]] |

## See Also
### Functions
* [[llPassTouches]]
* [[llPassCollisions]]
### Events
* Collision  – [[collision_start]]||[[collision_end]]
* Touch  – [[touch_start]]||[[touch_end]]
