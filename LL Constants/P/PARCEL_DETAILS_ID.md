# [Constant](constants): [[integer]] PARCEL_DETAILS_ID = 5;
Flag used with [[llGetParcelDetails]] to retrieve the parcel's 36-character UUID/key.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `5` |
| Used with | [[llGetParcelDetails]] |

## Caveats
* Division or joining of land will change the UUID of one or both parcels involved. [More info on the KB](https://wiki.secondlife.com/wiki/How_to_join_and_split_land). Changes to land name/desc/options/acess will NOT change the UUID. Nor will physical changes to the parcel such as new builds or terraforming.

## Examples
### Example 1
Two ways to create a chatted active link in-world to bring up a destination landmark window.

```LSL
default
{
    touch_start(integer nd) // Nice simple code but a long "anonymous" link...
    {       // ...and no dest position choice (returns the center of the parcel at zero Z).
        llOwnerSay("secondlife:///app/parcel/" +
                   llList2String(llGetParcelDetails(llGetPos(), [PARCEL_DETAILS_ID]), 0) +
                   "/about");
    }
    touch_end(integer nd) // Slightly more complex code but a short "decriptive" link...
    {                                           //  ...as well as dest position fine tuning.
        vector my_pos = llGetPos();
        llOwnerSay("http://slurl.com/secondlife/" +
                   llEscapeURL(llGetRegionName()) +
                   "/" +
                   ((string)llRound(my_pos.x)) +
                   "/" +
                   ((string)llRound(my_pos.y)) +
                   "/" +
                   ((string)llRound(my_pos.z)));
    }
}
```

## See Also
### Functions
* [[llGetParcelDetails]]
