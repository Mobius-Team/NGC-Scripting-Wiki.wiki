
| Contents | | | | | | | 
| :-----: | :---: | :---: | :---: | :---: | :---: | :---: |
| [Avatars](OS-Functions#avatars) | [NPCs](OS-Functions#npcs) | [Prim](OS-Functions#prim) | [Prim Drawing / Dynamic Texture](OS-Functions#prim-drawing--dynamic-texture) | [Notecard](OS-Functions#notecard) | [Sound](OS-Functions#sound) | [HTTP](OS-Functions#http) | 
| [Parcel](OS-Functions#parcel) | [Terrain](OS-Functions#terrain) | [Region / Parcel Environment ](OS-Functions#region--parcel-environment) | [Grid / Region Information](OS-Functions#grid--region-information) | [Administration](OS-Functions#administration) | [Script](OS-Functions#script) | [String Manipulation](OS-Functions#string-manipulation) | 
| [Misc](OS-Functions#misc) | [Deprecated ](OS-Functions#deprecated) | | | | | |

## Basic Info

### Avatars 
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osAddAgentToGroup]] |  |  |  |
| [[osAgentSaveAppearance]] |  | [[osAvatarName2Key]]  |  |
| [[osAvatarPlayAnimation]] |  | [[osAvatarStopAnimation]] |  |  
| [[osAvatarType]] |   | [[osCauseDamage]]  |  |
| [[osCauseHealing]] |   | [[osDetectedCountry]]  | |
| [[osDropAttachment]] |  | [[osDropAttachmentAt]] |  |
| [[osEjectFromGroup]] |  | [[osForceAttachToAvatar]] |  |
| [[osForceAttachToAvatarFromInventory]] |  | [[osForceAttachToOtherAvatarFromInventory]] |   |
| [[osForceDetachFromAvatar]] |   | [[osForceDropAttachment]] |   |
| [[osForceDropAttachmentAt]] |   | [[osForceOtherSit]] |   |
| [[osGetAgentIP]] |   | [[osGetAgents]] |   |
| [[osGetAgentCountry]] |   | [[osGetAvatarHomeURI]] |   |
| [[osGetAvatarList]] |   | [[osGetGender]] |   |
| [[osGetHealRate]] |   | [[osGetHealth]] |   |
| [[osGetNumberOfAttachments]] |   | [[osGrantScriptPermissions]] |   |
| [[osInviteToGroup]] |   | [[osKickAvatar]] |   |
| [[osOwnerSaveAppearance]] |   | [[osRevokeScriptPermissions]] |   |
| [[osSetHealRate]] |   | [[osSetHealth]] |   |
| [[osSetOwnerSpeed]] |   | [[osSetSpeed]] |   |
| [[osLocalTeleportAgent]] |   | [[osTeleportAgent]] |   |
| [[osTeleportOwner]] |   | [[osReplaceAgentEnvironment]] |   |

### NPCs
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osIsNpc]] |  | [[osNpcCreate]] |  |
| [[osGetNpcList]] |  | [[osNpcGetPos]] |  |
| [[osNpcGetRot]] |  | [[osNpcGetOwner]] |  |
| [[osNpcLookAt]] |  | [[osNpcLoadAppearance]] |  |
| [[osNpcMoveTo]] |  | [[osNpcMoveToTarget]] |  |
| [[osNpcPlayAnimation]] |  | [[osNpcRemove]] |  |
| [[osNpcSaveAppearance]] |  | [[osNpcSay]] |  |
| [[osNpcSayTo]] |  | [[osNpcSetProfileAbout]] |  |
| [[osNpcSetProfileImage]] |  | [[osNpcSetRot]] |  |
| [[osNpcShout]] |  | [[osNpcSit]] |  |
| [[osNpcStand]] |  | [[osNpcStopMoveToTarget]] |  |
| [[osNpcStopAnimation]] |  | [[osNpcTouch]] |  |
| [[osNpcWhisper]] |  |  |  |

### Prim
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osClearInertia]] |  | [[osClearObjectAnimations]] |  |
| [[osDie]] |  | [[osForceBreakAllLinks]] |  |
| [[osForceBreakLink]] |  | [[osForceCreateLink]] |  |
| [[osGetInertiaData]] |  | [[osGetInventoryItemKey]] |  |
| [[osGetInventoryName]] |  | [[osGetInventoryNames]] |  |
| [[osGetInventoryItemKeys]] |  | [[osGetInventoryDesc]] |  |
| [[osGetInventoryLastOwner]] |  | [[osGetLinkInventoryName]] |  |
| [[osGetLinkInventoryNames]] |  | [[osGetLinkInventoryItemKey]] |  |
| [[osGetLinkInventoryItemKeys]] |  | [[osGetLinkInventoryKey]] |  |
| [[osGetLinkInventoryDesc]] |  | [[osGiveLinkInventory]] |  |
| [[osGiveLinkInventoryList]] |  | [[osRemoveLinkInventory]] |  |
| [[osGetLastChangedEventKey]] |  | [[osGetLinkNumber]] |  |
| [[osGetLinkPrimitiveParams]] |  | [[osGetPrimitiveParams]] |  |
| [[osGetRezzingObject]] |  | [[osGetSitActiveRange]] |  |
| [[osGetLinkSitActiveRange]] |  | [[osGetSitTargetPos]] |  |
| [[osGetSitTargetRot]] |  | [[osGetStandTarget]] |  |
| [[osGetLinkStandTarget]] |  | [[osLinkParticleSystem]] |  |
| [[osMessageAttachments]] |  | [[osMessageObject]] |  |
| [[osParticleSystem]] |  | [[osSetInertia]] |  |
| [[osSetInertiaAsBox]] |  | [[osSetInertiaAsCylinder]] |  |
| [[osSetInertiaAsSphere]] |  | [[osSetPrimitiveParams]] |  |
| [[osSetProjectionParams]] |  | [[osSetSitActiveRange]] |  |
| [[osSetStandTarget]] |  | [[osSetLinkStandTarget]] |  |
| [[osTeleportObject]] |  | [[osVolumeDetect]] |  |
| [[osGetPrimCount]] |  | [[osGetSittingAvatarsCount]] |  |
| [[osSetLinkSitActiveRange]] |  |  |  |

### Prim Drawing / Dynamic Texture
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osDrawEllipse]] |  | [[osDrawFilledEllipse]] |  |
| [[osDrawFilledPolygon]] |  | [[osDrawFilledRectangle]] |  |
| [[osDrawImage]] |  | [[osDrawLine]] |  |
| [[osDrawPolygon]] |  | [[osDrawRectangle]] |  |
| [[osDrawResetTransform]] |  | [[osDrawRotationTransform]] |  |
| [[osDrawScaleTransform]] |  | [[osDrawText]] |  |
| [[osDrawTranslationTransform]] |  | [[osGetDrawStringSize]] |  |
| [[osMovePen]] |  | [[osSetFontName]] |  |
| [[osSetFontSize]] |  | [[osSetPenCap]] |  |
| [[osSetPenColor]] |  | [[osSetPenSize]] |  |
| [[osSetDynamicTextureData]] |  | [[osSetDynamicTextureDataFace]] |  |
| [[osSetDynamicTextureDataBlend]] |  | [[osSetDynamicTextureDataBlendFace]] |  |
| [[osSetDynamicTextureURL]] |  | [[osSetDynamicTextureURLBlend]] |  |
| [[osSetDynamicTextureURLBlendFace]] |  |  |  |
 
 
### Notecard
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osGetNotecard]] |  | [[osGetNotecardLine]] |  |
| [[osGetNumberOfNotecardLines]] |  | [[osMakeNotecard]] |  | 
 
### Sound
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osAdjustSoundVolume]] |  | [[osCollisionSound]] |  |
| [[osLoopSound]] |  | [[osLoopSoundMaster]] |  |
| [[osLoopSoundSlave]] |  | [[osPlaySound]] |  |
| [[osPlaySoundSlave]] |  | [[osPreloadSound]] |  |
| [[osSetSoundRadius]] |  | [[osStopSound]] |  |
| [[osTriggerSound]] |  | [[osTriggerSoundLimited]] |  |
| [[osTriggerSoundAtPos]] |![[NGC](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/NGC.png)](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/NGC.png)  |  |  |
 
### HTTP
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osRequestSecureURL]] |  | [[osRequestURL]] |  |
| [[osSetContentType]] |  |  |
 
 
### Parcel
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osParcelJoin]] |  | [[osParcelSubdivide]] |  |
| [[osGetParcelDwell]] |  | [[osSetParcelDetails]] |  |
| [[osGetParcelDetails]] |  | [[osGetParcelIDs]] |  |
| [[osGetParcelID]] |  |  |  |

### Terrain
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osGetTerrainHeight]] |  | [[osSetTerrainHeight]] |  |
| [[osSetTerrainTexture]] |  | [[osSetTerrainTextures]] |  |
| [[osSetTerrainTextureHeight]] |  | [[osTerrainFlush]] |  |
 
### Region / Parcel Environment
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osGetCurrentSunHour]] |  | [[osGetApparentTime]] |  |
| [[osGetApparentTimeString]] |  | [[osGetApparentRegionTime]] |  |
| [[osGetApparentRegionTimeString]] |  | [[osGetWindParam]] |  |
| [[osSetRegionWaterHeight]] |  | [[osSetWindParam]] |  |
| [[osWindActiveModelPluginName]] |  | [[osReplaceParcelEnvironment]] |  |
| [[osReplaceRegionEnvironment]] |  | [[osResetEnvironment]] |  |

### Grid / Region Information 
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osCheckODE]] |  | [[osGetGridCustom]] |  |
| [[osGetGridGatekeeperURI]] |  | [[osGetGridHomeURI]] |  |
| [[osGetGridLoginURI]] |  | [[osGetGridName]] |  |
| [[osGetGridNick]] |  | [[osGetMapTexture]] |  |
| [[osGetPhysicsEngineName]] |  | [[osGetPhysicsEngineType]] |  |
| [[osGetRegionMapTexture]] |  | [[osGetRegionSize]] |  |
| [[osGetRegionStats]] |  | [[osGetScriptEngineName]] |  |
| [[osGetSimulatorMemory]] |  | [[osGetSimulatorMemoryKB]] |  |
| [[osGetSimulatorVersion]] |  | [[osLoadedCreationDate]] |  |
| [[osLoadedCreationID]] |  | [[osLoadedCreationTime]] |  |

### Administration
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osConsoleCommand]] |  | [[osRegionNotice]] |  |
| [[osRegionRestart]] |  | [[osSetParcelMediaURL]] |  |
| [[osSetParcelMusicURL]] |  | [[osSetParcelSIPAddress]] |  |

### Script
| Function | Description |
| :------: | :---------- |
| [[osResetAllScripts]] |  |

### String Manipulation
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osFormatString]] |  | [[osListenRegex]] |  |
| [[osMatchString]] |  | [[osRegexIsMatch]] |  |
| [[osReplaceString]] |  | [[osStringSubString]] |  |
| [[osStringStartsWith]] |  | [[osStringEndsWith]] |  |
| [[osStringIndexOf]] |  | [[osStringLastIndexOf]] |  |
| [[osStringRemove]] |  | [[osStringReplace]] |  |

### Misc
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osAESEncrypt]] |  | [[osAESEncryptTo]] |  |
| [[osAngleBetween]] |  | [[osApproxEquals]] |  |
| [[osGetPSTWallclock]] |  | [[osListAs]] |  |
| [[osListSortInPlace]] |  | [[osListSortInPlaceStrided]] |  |
| [[osIsUUID]] |  | [[osIsNotValidNumber]] |  |
| [[osKey2Name]] |  | [[osMax]] |  |
| [[osMin]] |  | [[osRound]] |  |
| [[osSHA256]] |  | [[osSlerp]] |  |
| [[osUnixTimeToTimestamp]] |  | [[osVecDistSquare]] |  |
| [[osVecMagSquare]] |  |  |  |
 
### Deprecated
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osList2Double]] |  | [[osGrantScriptPermissions]] |  |
| [[osRevokeScriptPermissions]] |  | [[osGetSunParam]] |  |
| [[osSetEstateSunSettings]] |  | [[osSetRegionSunSettings]] |  |
| [[osSetSunParam]] |  | [[osSetPrimFloatOnWater]] |  |