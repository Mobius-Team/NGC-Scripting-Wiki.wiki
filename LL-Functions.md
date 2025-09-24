This category contains built-in LSL functions. 
# Mutability
All types in LSL are immutable (they can't be mutated by side effect), variables can only be changed by being overwritten. There is no way to modify a variable's value indirectly; the only way is through direct interaction with a storing operator (=, +=, -=, *=, /=, %=, ++, --).

* Built-in functions will never modify the variables used as parameters.
* User functions that change the values of parameters inside the function scope will not have those changes applied to the variables that supplied those parameters. 

***
|**Nav:** | [A](LL-Functions#a) | [B](LL-Functions#b) | [C](LL-Functions#c) | [D](LL-Functions#d) | [E](LL-Functions#e) | [F](LL-Functions#f) | [G](LL-Functions#g) | [H](LL-Functions#h) | [I](LL-Functions#i) | [J](LL-Functions#j) | [K](LL-Functions#k) | [L](LL-Functions#l) | [M](LL-Functions#m) | [N](LL-Functions#n) | [O](LL-Functions#o) | [P](LL-Functions#p) | [R](LL-Functions#r) | [S](LL-Functions#s) | [T](LL-Functions#t) | [U](LL-Functions#u) | [V](LL-Functions#v) | [W](LL-Functions#w) | [X](LL-Functions#x) |
| :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: |

***

| **Key** | **Description** |
| :------: | :---------- |
|  |The function was recently added. |
|  |This function has been updated recently. |
|  |This function requires an experience. |
|  |The function has been deprecated but still works. It is best to avoid functions marked as deprecated. |
|  |The function has not only been deprecated, it has been removed. Do not use functions marked as removed. |
|  |The function has not been implemented. Do not use functions marked as not implemented. |
|  |This is an experimental function currently being tested on the dev branch. |
|  |This function is marked as broken and may not work. |
|  |The function requires god-mode. Functions marked as such cannot be used |
|  |This function requires a Grid Owned experience. |
|  |This function has been requested by several users and has not been implemented. Do not use functions marked as requested. |![alt](url)


***

## A
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llAbs]] |  | [[llAcos]] |  |
| [[llAddToLandBanList]] |  | [[llAddToLandList]] |  |
| [[llAdjustDamage]] |  | [[llAdjustSoundVolume]] |  |
| [[llAgentInExperince]] |  | [[llAllowInventoryDrop]] |  |
| [[llAngleBetween]] |  | [[llApplyImpulse]] |  |
| [[llApplyRotationalImpulse]] |  | [[llAsin]] |  |
| [[llAtan2]] |  | [[llAttachToAvatar]] |  |
| [[llAttachToAvatarTemp]] |  | [[llAvatarOnLinkSitTarget]] |  |
| [[llAvatarOnSitTarget]] |  | [[llAxes2Rot]] |  |
| [[llAxisAngle2Rot]] |  |  |  |


## B
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llBase64ToInteger]] |  | [[llBase64ToString]] |  
| [[llBreakAllLinks]] |  | [[llBreakLink]] |

## C
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llCastRay]] |  | [[llCeil]] |  |
| [[llChar]] |  | [[llCharCameraParams]] |  |
| [[llClearLinkMedia]] |  | [[llClearPrimMedia]] |  |
| [[llCloseRemoteDataChannel]] |  | [[llCloud]] |  |
| [[llCollisionSound]] |  | [[llCollisionSprite]] |  |
| [[llComputeHash]] |  | [[llCos]] |  |
| [[llCreateCharacter]] |  | [[llCreateKeyValue]] |  |
| [[llCreateLink]] |  | [[llCSV2List]] |  |

## D
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llDamage]] |  | [[llDataSizeKeyValue]] |  |
| [[llDeleteCharacter]] |  | [[llDeleteKeyValue]] |  |
| [[llDeleteSubList]] |  | [[llDeleteSubString]] |  |
| [[llDerezObject]] |  | [[llDetachFromAvatar]] |  |
| [[llDetectedDamage]] |  | [[llDetectedGrab]] |  |
| [[llDetectedGroup]] |  | [[llDetectedKey]] |  |
| [[llDetectedLinkNumber]] |  | [[llDetectedName]] |  |
| [[llDetectedOwner]] |  | [[llDetectedPos]] |  |
| [[llDetectedRezzer]] |  | [[llDetectedRot]] |  |
| [[llDetectedTouchBinormal]] |  | [[llDetectedTouchFace]] |  |
| [[llDetectedTouchNormal]] |  | [[llDetectedTouchPos]] |  |
| [[llDetectedTouchST]] |  | [[llDetectedTouchUV]] |  |
| [[llDetectedType]] |  | [[llDetectedVel]] |  |
| [[llDialog]] |  | [[llDie]] |  |
| [[llDumpList2String]] |  |  |  |

## E
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llEdgeOfWorld]] |  | [[llEjectFromLand]] |  |
| [[llEmail]] |  | [[llEscapeURL]] |  |
| [[llEuler2Rot]] |  | [[llEvade]] |  |
| [[llExecCharacterCmd]] |  |  |  |

## F
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llFabs]] |  | [[llFindNotecardTextSync]] |  | 
| [[llFleeFrom]] |  | [[llFloor]] |  | 
| [[llForceMouselook]] |  | [[llFrand]] |  | 

## G
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llGenerateKey]] |  | [[llGetAccel]] |  |
| [[llGetAgentInfo]] |  | [[llGetAgentLanguage]] |  |
| [[llGetAgentList]] |  | [[llGetAgentSize]] |  |
| [[llGetAlpha]] |  | [[llGetAndResetTime]] |  |
| [[llGetAnimation]] |  | [[llGetAnimationList]] |  |
| [[llGetAnimationOverride]] |  | [[llGetAttached]] |  |
| [[llGetAttachedList]] |  | [[llGetAttachedListFiltered]] |  |
| [[llGetBoundingBox]] |  | [[llGetCameraAspect]] |  |
| [[llGetCameraFOV]] |  | [[llGetCameraPos]] |  |
| [[llGetCameraRot]] |  | [[llGetCenterOfMass]] |  |
| [[llGetClosestNavPoint]] |  | [[llGetColor]] |  |
| [[llGetCreator]] |  | [[llGetDate]] |  |
| [[llGetDayLength]] |  | [[llGetDayOffset]] |  |
| [[llGetDisplayName]] |  | [[llGetEnergy]] |  |
| [[llGetEnv]] |  | [[llGetEnvironment]] |  |
| [[llGetExperienceDetails]] |  | [[llGetExperienceErrorMessage]] |  |
| [[llGetForce]] |  | [[llGetFreeMemory]] |  |
| [[llGetFreeURLs]] |  | [[llGetGeometricCenter]] |  |
| [[llGetGMTclock]] |  | [[llGetHealth]] |  |
| [[llGetHTTPHeader]] |  | [[llGetInventoryAcquireTime]] |  |
| [[llGetInventoryCreator]] |  | [[llGetInventoryKey]] |  |
| [[llGetInventoryName]] |  | [[llGetInventoryDesc]] |  |
| [[llGetInventoryNumber]] |  | [[llGetInventoryPermMask]] |  |
| [[llGetInventoryType]] |  | [[llGetKey]] |  |
| [[llGetLandOwnerAt]] |  | [[llGetLinkKey]] |  |
| [[llGetLinkMedia]] |  | [[llGetLinkName]] |  |
| [[llGetLinkNumber]] |  | [[llGetLinkNumberOfSides]] |  |
| [[llGetLinkPrimitiveParams]] |  | [[llGetLinkSitFlags]] |  |
| [[llGetListEntryType]] |  | [[llGetListLength]] |  |
| [[llGetLocalPos]] |  | [[llGetLocalRot]] |  |
| [[llGetMass]] |  | [[llGetMassMKS]] |  |
| [[llGetMaxScaleFactor]] |  | [[llGetMemoryLimit]] |  |
| [[llGetMinScaleFactor]] |  | [[llGetMoonDirection]] |  |
| [[llGetMoonRotation]] |  | [[llGetNextEmail]] |  |
| [[llGetNotecardLine]] |  | [[llGetNotecardLineSync]] |  |
| [[llGetNumberOfNotecardLines]] |  | [[llGetNumberOfPrims]] |  |
| [[llGetNumberOfSides]] |  | [[llGetObjectAnimationNames]] |  |
| [[llGetObjectDesc]] |  | [[llGetObjectDetails]] |  |
| [[llGetObjectLinkKey]] |  | [[llGetObjectMass]] |  |
| [[llGetObjectName]] |  | [[llGetObjectPermMask]] |  |
| [[llGetObjectPrimCount]] |  | [[llGetOmega]] |  |
| [[llGetOwner]] |  | [[llGetOwnerKey]] |  |
| [[llGetParcelDetails]] |  | [[llGetParcelFlags]] |  |
| [[llGetParcelMaxPrims]] |  | [[llGetParcelMusicURL]] |  |
| [[llGetParcelPrimCount]] |  | [[llGetParcelPrimOwners]] |  |
| [[llGetPermissions]] |  | [[llGetPermissionsKey]] |  |
| [[llGetPhysicsMaterial]] |  | [[llGetPos]] |  |
| [[llGetPrimitiveParams]] |  | [[llGetPrimMediaParams]] |  |
| [[llGetRegionAgentCount]] |  | [[llGetRegionCorner]] |  |
| [[llGetRegionDayLength]] |  | [[llGetRegionDayOffset]] |  |
| [[llGetRegionFlags]] |  | [[llGetRegionFPS]] |  |
| [[llGetRegionMoonDirection]] |  | [[llGetRegionMoonRotation]] |  |
| [[llGetRegionName]] |  | [[llGetRegionSunDirection]] |  |
| [[llGetRegionSunRotation]] |  | [[llGetRegionTimeDilation]] |  |
| [[llGetRegionTimeOfDay]] |  | [[llGetRenderMaterial]] |  |
| [[llGetRootPosition]] |  | [[llGetRootRotation]] |  |
| [[llGetRot]] |  | [[llGetScale]] |  |
| [[llGetScriptName]] |  | [[llGetScriptState]] |  |
| [[llGetSimStats]] |  | [[llGetSimulatorHostname]] |  |
| [[llGetSPMaxMemory]] |  | [[llGetStartParameter]] |  |
| [[llGetStartString]] |  | [[llGetStaticPath]] |  |
| [[llGetStatus]] |  | [[llGetSubString]] |  |
| [[llGetSunDirection]] |  | [[llGetSunRotation]] |  |
| [[llGetTexture]] |  | [[llGetTextureOffset]] |  |
| [[llGetTextureRot]] |  | [[llGetTextureScale]] |  |
| [[llGetTime]] |  | [[llGetTimeOfDay]] |  |
| [[llGetTimestamp]] |  | [[llGetTorque]] |  |
| [[llGetUnixTime]] |  | [[llGetUsedMemory]] |  |
| [[llGetUsername]] |  | [[llGetVel]] |  |
| [[llGetVisualParams]] |  | [[llGetWallclock]] |  |
| [[llGiveAgentInventory]] |  | [[llGiveInventory]] |  |
| [[llGiveInventoryList]] |  | [[llGiveMoney]] |  |
| [[llGodLikeRezObject]] |  | [[llGround]] |  |
| [[llGroundContour]] |  | [[llGroundNormal]] |  |
| [[llGroundRepel]] |  | [[llGroundSlope]] |  |

## H
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llHash]] | | [[llHMAC]] | |
| [[llHTTPRequest]] | | [[llHTTPResponse]] | |

## I
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llInsertString]] | | [[llInstantMessage]] | |
| [[llIntegerToBase64]] | | [[llIsFriend]] | |
| [[llIsLinkGLTFMaterial]] | | | 

## J
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llJson2List]] | | [[llJsonGetValue]] | |
| [[llJsonSetValue]] | | [[llJsonValueType]] | |

## K
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llKey2Name]] | | [[llKeyCountKeyValue]] | |
| [[llKeysKeyValue]] | | | 

## L
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llLinear2sRGB]] |  | [[llLinkAdjustSoundVolume]] |  |
| [[llLinkParticleSystem]] |  | [[llLinkPlaySound]] |  |
| [[llLinksetDataAvailable]] |  | [[llLinksetDataCountFound]] |  |
| [[llLinksetDataCountKeys]] |  | [[llLinksetDataDelete]] |  |
| [[llLinksetDataDeleteFound]] |  | [[llLinksetDataDeleteProtected]] |  |
| [[llLinksetDataFindKeys]] |  | [[llLinksetDataListKeys]] |  |
| [[llLinksetDataRead]] |  | [[llLinksetDataReadProtected]] |  |
| [[llLinksetDataReset]] |  | [[llLinksetDataWrite]] |  |
| [[llLinksetDataWriteProtected]] |  | [[llLinkSetSoundQueueing]] |  |
| [[llLinkSetSoundRadius]] |  | [[llLinkSitTarget]] |  |
| [[llLinkStopSound]] |  | [[llList2CSV]] |  |
| [[llList2Float]] |  | [[llList2Integer]] |  |
| [[llList2Json]] |  | [[llList2Key]] |  |
| [[llList2List]] |  | [[llList2ListSlice]] |  |
| [[llList2ListStrided]] |  | [[llList2Rot]] |  |
| [[llList2String]] |  | [[llList2Vector]] |  |
| [[llListen]] |  | [[llListenControl]] |  |
| [[llListenRemove]] |  | [[llListFindList]] |  |
| [[llListFindListNext]] |  | [[llListFindStrided]] |  |
| [[llListInsertList]] |  | [[llListRandomize]] |  |
| [[llListReplaceList]] |  | [[llListSort]] |  |
| [[llListSortStrided]] |  | [[llListStatistics]] |  |
| [[llLoadURL]] |  | [[llLog]] |  |
| [[llLog10]] |  | [[llLookAt]] |  |
| [[llLoopSound]] |  | [[llLoopSoundMaster]] |  |
| [[llLoopSoundSlave]] |  |  |  |

## M
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llMakeExplosion]] |  | [[llMakeFire]] |  |
| [[llMakeFountain]] |  | [[llMakeSmoke]] |  |
| [[llManageEstateAccess]] |  | [[llMapBeacon]] |  |
| [[llMapDestination]] |  | [[llMD5String]] |  |
| [[llMessageLinked]] |  | [[llMinEventDelay]] |  |
| [[llModifyLand]] |  | [[llModPow]] |  |
| [[llMoveToTarget]] |  |  |  |

## N
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llName2Key]] |  | [[llNavigateTo]] |  |

## O
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llOffsetTexture]] |  | [[llOpenFloater]] |  |
| [[llOpenRemoteDataChannel]] |  | [[llOrd]] |  |
| [[llOverMyLand]] |  | [[llOwnerSay]] |  |

## P
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llParcelMediaCommandList]] |  | [[llParcelMediaQuery]] |  |
| [[llParseString2List]] |  | [[llParseStringKeepNulls]] |  |
| [[llParticleSystem]] |  | [[llPassCollisions]] |  |
| [[llPassTouches]] |  | [[llPatrolPoints]] |  |
| [[llPlaySound]] |  | [[llPlaySoundSlave]] |  |
| [[llPointAt]] |  | [[llPow]] |  |
| [[llPreloadSound]] |  | [[llPursue]] |  |
| [[llPushObject]] |  |  |  |

## R
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llReadKeyValue]] |  | [[llRefreshPrimURL]] |  |
| [[llRegionSay]] |  | [[llRegionSayTo]] |  |
| [[llReleaseCamera]] |  | [[llReleaseControls]] |  |
| [[llReleaseURL]] |  | [[llRemoteDataReply]] |  |
| [[llRemoteDataSetRegion]] |  | [[llRemoteLoadScript]] |  |
| [[llRemoteLoadScriptPin]] |  | [[llRemoveFromLandBanList]] |  |
| [[llRemoveFromLandPassList]] |  | [[llRemoveInventory]] |  |
| [[llRemoveVehicleFlags]] |  | [[llReplaceAgentEnvironment]] |  |
| [[llReplaceEnvironment]] |  | [[llReplaceSubString]] |  |
| [[llRequestAgentData]] |  | [[llRequestDisplayName]] |  |
| [[llRequestExperiencePermissions]] |  | [[llRequestInventoryData]] |  |
| [[llRequestPermissions]] |  | [[llRequestSecureURL]] |  |
| [[llRequestSimulatorData]] |  | [[llRequestURL]] |  |
| [[llRequestUserKey]] |  | [[llRequestUsername]] |  |
| [[llResetAnimationOverride]] |  | [[llResetLandBanList]] |  |
| [[llResetLandPassList]] |  | [[llResetOtherScript]] |  |
| [[llResetScript]] |  | [[llResetTime]] |  |
| [[llReturnObjectsByID]] |  | [[llReturnObjectsByOwner]] |  |
| [[llRezAtRoot]] |  | [[llRezObject]] |  |
| [[llRezObjectWithParams]] |  | [[llRot2Angle]] |  |
| [[llRot2Axis]] |  | [[llRot2Euler]] |  |
| [[llRot2Fwd]] |  | [[llRot2Left]] |  |
| [[llRot2Up]] |  | [[llRotateTexture]] |  |
| [[llRotBetween]] |  | [[llRotLookAt]] |  |
| [[llRotTarget]] |  | [[llRotTargetRemove]] |  |
| [[llRound]] |  |  |  |

## S
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llSameGroup]] |  | [[llSay]] | |
| [[llScaleByFactor]] | | [[llScaleTexture]] | |
| [[llScriptDanger]] | | [[llScriptProfiler]]  | |
| [[llSendRemoteData]] | | [[llSensor]] | |
| [[llSensorRemove]] | | [[llSensorRepeat]] | |
| [[llSetAgentEnvironment]] | | [[llSetAgentRot]] | |
| [[llSetAlpha]] | | [[llSetAngularVelocity]] | |
| [[llSetAnimationOverride]] | | [[llSetBuoyancy]] | |
| [[llSetCameraAtOffset]] | | [[llSetLinkCamera]] | |
| [[llSetCameraEyeOffset]] | | [[llSetCameraParams]] |
| [[llSetClickAction]] | | [[llSetColor]] | 
| [[llSetContentType]] | | [[llSetDamage]] | 
| [[llSetEnvironment]] | | [[llSetForce]] | 
| [[llSetForceAndTorque]] | |  [[llSetGroundTexture]] | 
| [[llSetHoverHeight]] |  | [[llSetInventoryPermMask]] | 
| [[llSetKeyframedMotion]] | |  [[llSetLinkAlpha]] | 
| [[llSetLinkColor]] |  | [[llSetLinkGLTFOverrides]] | 
| [[llSetLinkMedia]] |  | [[llSetLinkRenderMaterial]] | 
| [[llSetLinkSitFlags]] |  | [[llSetLinkTexture]] | 
| [[llSetLinkTextureAnim]] |  | [[llSetLocalRot]] | 
| [[llSetMemoryLimit]] |  | [[llSetObjectDesc]] | 
| [[llSetObjectName]] |  | [[llSetObjectPermMask]] | 
| [[llSetParcelMusicURL]] |  | [[llSetPayPrice]] | 
| [[llSetPhysicsMaterial]] |  | [[llSetPos]] | 
| [[llSetLinkPrimitiveParams]] |  | [[llSetLinkPrimitiveParamsFast]] | 
| [[llSetPrimitiveParams]] |  | [[llSetPrimMediaParams]] | 
| [[llSetPrimURL]] |  | [[llSetRegionPos]] | 
| [[llSetRemoteScriptAccessPin]] |  | [[llSetRenderMaterial]] | 
| [[llSetRot]] |  | [[llSetScale]] | 
| [[llSetScriptState]] |  | [[llSetSculptAnim]] | 
| [[llSetSitText]] |  | [[llSetSoundQueueing]] | 
| [[llSetSoundRadius]] |  | [[llSetStatus]] | 
| [[llSetText]] |  | [[llSetTexture]] | 
| [[llSetTextureAnim]] |  | [[llSetTimerEvent]] | 
| [[llSetTorque]] |  | [[llSetTouchText]] | 
| [[llSetVehicleFlags]] |  | [[llSetVehicleFloatParam]] | 
| [[llSetVehicleRotationParam]] |  | [[llSetVehicleType]] | 
| [[llSetVehicleVectorParam]] | |  [[llSetVelocity]] | 
| [[llSHA1String]]  | | [[llSHA256String]] | 
| [[llShout]] |  | [[llSignRSA]] | 
| [[llSin]] |  | [[llSitOnLink]] | 
| [[llSitTarget]] | |  [[llSleep]] | 
| [[llSound]] |  | [[llSoundPreload]] | 
| [[llSqrt]] | |  [[llsRGB2Linear]] | 
| [[llStartAnimation]] |  | [[llStartObjectAnimation]] | 
| [[llStopAnimation]] | |  [[llStopHover]] | 
| [[llStopLookAt]] | |  [[llStopMoveToTarget]] | 
| [[llStopObjectAnimation]] |  | [[llStopPointAt]] | 
| [[llStopSound]] |  | [[llStringLength]] |  | 
| [[llStringToBase64]] | | | |

## T
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llTakeCamera]] |  | [[llTakeControls]] |
| [[llTan]] | | [[llTarget]] | |
| [[llTargetOmega]] | | [[llTargetRemove]] |  |
| [[llTeleportAgent]] | | [[llTeleportAgentGlobalCoords]] |  |
| [[llTeleportAgentHome]] | | [[llTextBox]] |  |
| [[llToLower]] | | [[llToUpper]] |  | 
| [[llTransferLindenDollars]] | | [[llTriggerSound]] |  |
| [[llTriggerSoundLimited]] | | | |

## U
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llUnescapeURL]] |  | [[llUnSit]] |  |
| [[llUpdateCharacter]] |  | [[llUpdateKeyValue]] |  |

## V
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llVecDist]] |  | [[llVecMag]] |  |
| [[llVecNorm]] |  | [[llVerifyRSA]] |  |
| [[llVolumeDetect]] |  |  |  |

## W
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[llWanderWithin]] |  | [[llWater]] |  |
| [[llWhisper]] |  | [[llWind]] |  |
| [[llWorldPosToHUD]] |  |  |  |

## X
| Function | Description | Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- | :------: | :---------- |
| [[llXorBase64]] |  | [[llXorBase64Strings]] |  | [[llXorBase64StringsCorrect]] |  | 