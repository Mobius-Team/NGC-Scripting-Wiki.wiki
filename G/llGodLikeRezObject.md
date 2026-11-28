# [Function](functions): llGodLikeRezObject( [[key]] id, [[vector]] pos );
![God](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/God.png)
Rezzes an object directly from a UUID specified by id at the position pos, provided the owner has the god-bit set.

   * [[key]] **id** – Asset UUID of the object to rez.
   * [[vector]] **pos** – Position vector in region coordinates where the object will be rezzed.

## Caveats
   * This function requires god mode and cannot be used by normal scripts.

## Examples
### Example 1
```LSL
// This will only work if you have the god-bit set.
key object = "a822ff2b-ff02-461d-b45d-dcd10a2de0c2"; // Our object key
vector pos = <127,127,50>; // Our object pos
llGodLikeRezObject(object, pos); // This will rez the object
```
