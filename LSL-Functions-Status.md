This page will be updated to reflect ALL current LL-LSL Functions including those which are not supported in OpenSimulator.
These unsupported functions are there to show what is implemented & not.

There is a total of 415 LL Functions as of this pages last update. 
**NOTE:** At this time this page might not be 100% accurate. We need to test all functions listed to confirm.

 | Functions  | # |
 | --- | :---: |
 |  Deprecated Functions: |  12 |
 |  God Mode Functions: | 3 |
 |  Pathfinding Functions: | 12 |
 |  Experience Functions: | need to check |
 |  Total remaining functions: | 389 |

## Fully Implemented 
| Function | Comments |
| :---: | :---: |
| [[llAbs]] |  |
| [[llAcos]] |  |
| [[llAddToLandBanList]] |  |
| [[llAddToLandPassList]] |  |
| [[llAdjustSoundVolume]] |  |
| [[llAllowInventoryDrop]] |  |
| [[llAngleBetween]] |  |
| [[llRequestSimulatorData]] | Will only report status as up, if the region is registered to grid service, otherwise unknown. Does not test the actual connection or any status of a region. Does not return a specific version string.  |
| [[llAsin]] |  |
| [[llAsin2]] |  |
| [[llAttachToAvatar]] |  |
| [[llAttachToAvatarTemp]] |  |
| [[llAvatarOnLinkSitTarget]] |  |
| [[llAvatarOnSitTarget]] |  |
| [[llAxes2Rot]] |  |
| [[llAxisAngle2Rot]] |  |
| [[llBase64ToInteger]] |  |
| [[llBase64ToString]] |  |
| [[llBreakAllLinks]] |  |
| [[llBreakLink]] |  |
| [[llCastRay]] |  |
| [[llCeil]] |  |
| [[llChar]] |  |
| [[llClearCameraParams]] |  |
| [[llClearLinkMedia]] |  |
| [[llClearPrimMedia]] |  |
| [[llCloseRemoreDataChannel]] |  |
| [[llCloud]] |  |
| [[llCollisionFilter]] |  |
| [[llCollisionSound]] |  |
| [[llCollisionSprite]] |  |
| [[llCos]] |  |
| [[llCreateKeyValue]] | Experience Tools, ported to NGC by Stolen Ruby |
| [[llCreateLink]] |  |
| [[llCSV2List]] |  |
| [[llDataSizeKeyValue]] |  |
| [[llDeleteKeyValue]] |  |
| [[llDeleteSubList]] |  |
| [[llDeleteSubString]] |  |
| [[llDetachFromAvatar]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |
| [[ll]] |  |

## Partially Implemented
| Function | Comments |
| :---: | :---: |
| [[llApplyImpulse]] |  |
| [[llDetectedGrab]] |  |
| [[llGetAgentInfo]] |  |
| [[llGetAgentLanguage]] |  |
| [[llGetAlpha]] |  |
| [[llGetBoundingBox]] |  |
| [[llGetColor]] |  |
| [[llGetEnergy]] |  |
| [[llGetGeometricCenter]] |  |
| [[llGetNotecardLine]] |  |
| [[llGetNumberOfNotecardLines]] |  |
| [[llGetObjectDetails]] |  |
| [[llGetPrimitiveParams]] |  |
| [[llGetRegionFPS]] |  |
| [[llGetStartParameter]] |  |
| [[llGetSubString]] |  |
| [[llGetTimeOfDay]] |  |
| [[llGiveInventory]] |  |
| [[llGroundContour]] |  |
| [[llGroundNormal]] |  |
| [[llJson2List]] |  |
| [[llJsonGetValue]] |  |
| [[llJsonSetValue]] |  |
| [[llJsonValueType]] |  |
| [[llList2Json]] |  |
| [[llMapDestination]] |  |
| [[llParcelMediaQuery]] |  |
| [[llParseString2List]] |  |
| [[llReleaseURL]] |  |
| [[llRemoteLoadScriptPin]] |  |
| [[llRequestSecureURL]] |  |
| [[llRequestURL]] |  |
| [[llSetBuoyancy]] |  |
| [[llSetCamaraParams]] |  |
| [[llSetForce]] |  |
| [[llSetSoundRadius]] |  |
| [[llSetStatus]] |  |
| [[llSetVehicleFloatParam]] |  |
| [[llSetVehicleRotationParam]] |  |
| [[llSetVehicleType]] |  |
| [[llSetVehicleVectorParam]] |  |
| [[llTransferLindenDollars]] |  |

## Ready for Testing
| Function | Comments |
| :---: | :---: |
|  |  |

## Tested/Fail 
| Function | Comments |
| :---: | :---: |
|  |  |

## Deprecated 
| Function | Comments |
| :---: | :---: |
| [[llMakeFire]] |  |

## Not supported
| Function | Comments |
| :---: | :---: |
| [[llCreateCharacter]] | LL Pathfinding Only. Currently not in OpenSimulator or NGC |
|[[llDeleteCharacter]] | LL Pathfinding Only. Currently not in OpenSimulator or NGC |
| [[llEvade]] | LL Pathfinding Only. Currently not in OpenSimulator or NGC |