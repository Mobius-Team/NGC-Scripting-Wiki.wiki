# [Constant](constants): [[integer]] PRIM_NAME = 27;
Prim parameter [PRIM_NAME, string name] to get or set the prim's name (equivalent to [[llGetObjectName]]/llSetObjectName).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `27` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Examples
### Example 1
These are code fragments only

```LSL
    string NameOfThisPrim = llList2String( llGetPrimitiveParams( [PRIM_NAME] ), 0);
```
### Example 2
In cases like this where a list only contains one entry, we can get away with a shortcut:-

```LSL
    string NameOfThisPrim = (string) llGetPrimitiveParams( [PRIM_NAME] );
```

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llSetLinkPrimitiveParamsFast]]
* [[llGetPrimitiveParams]]
* [[llGetLinkPrimitiveParams]]
* [[llGetObjectName]]
* [[llSetObjectName]]
* [[llGetLinkName]]
