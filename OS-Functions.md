
| Contents | | | | | | | 
| :-----: | :---: | :---: | :---: | :---: | :---: | :---: |
| [Avatars](OS-Functions#avatars) | [NPCs](OS-Functions#npcs) | [Prim](OS-Functions#prim) | [Prim Drawing / Dynamic Texture](OS-Functions#prim-drawing--dynamic-texture) | [Notecard](OS-Functions#notecard) | [Sound](OS-Functions#sound) | [HTTP](OS-Functions#http) | 
| [Parcel](OS-Functions#parcel) | [Terrain](OS-Functions#terrain) | [Region / Parcel Environment ](OS-Functions#region--parcel-environment) | [Grid / Region Information](OS-Functions#grid--region-information) | [Administration](OS-Functions#administration) | [Script](OS-Functions#script) | [String Manipulation](OS-Functions#string-manipulation) | 
| [Misc](OS-Functions#misc) | [Deprecated ](OS-Functions#deprecated) | | | | | |

## Basic Info
### OSSL Function Permissions
> Several OSSL functions have execution permission control to prevent abusive or dangerous use.
> 
> This is controlled by files osslDefaultEnable.ini and osslEnable.ini, by default in folder bin/config-include
> The use logic of these two files is identical to OpenSimDefaults.ini and OpenSim.ini
> 
> Older OpenSimulator versions only used file osslEnable.ini.
> Some older OpenSimulator versions had checks for all OSSLfunctions.
> That made no sense for many functions, so now many are always allowed wasting no time on useless checks.
> 
> For details about these permissions, please read file OpenSimDefaults.ini

### osslDefaultEnable.ini
> This file contains the defaults for OSSL execution permissions set by OpenSimulator dev team.
> Instead of changing defaults defined in code, the OpenSimulator dev team may decide to just make changes in this file.
> This file was not present on older OpenSimulator versions.
> If you need to change permissions, copy the respective entry to osslEnable.ini and modify there.

### osslEnable.ini
> This file contains the local overrides for OSSL permissions.
> It is read after osslDefaultEnable.ini, and any entry on it replaces the old one.
> This file is not provided on code packages, an osslEnable.ini.example is.
> At first time setup, you will need to copy the example file to osslEnable.ini and then edit it for your needs, using osslDefaults.ini as 
> reference.
> This was the only file used on older OpenSimulator versions. 

### Avatars 
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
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
| [[osNpcLookAt]] |  | [[osNpcLoadAppearence]] |  |
| [[osNpcMoveTo]] |  | [[osNpcMoveToTarget]] |  |
| [[osNpcPlayAnimation]] |  | [[osNpcRemove]] |  |
| [[osNpcSaveAppearence]] |  | [[osNpcSay]] |  |
| [[osNpcSayTo]] |  | [[osNpcSetProfileAbout]] |  |
| [[osNpcSetProfileImage]] |  | [[osNpcSetRot]] |  |
| [[osNpcSetShout]] |  | [[osNpcSit]] |  |
| [[osNpcStand]] |  | [[osNpcStopMoveToTarget]] |  |
| [[osNpcStopAnimation]] |  | [[osNpcTouch]] |  |
| [[osNpcWhisper]] |  |  |  |

### Prim
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osClearIneria]] |  | [[osClearObjectAnimations]] |  |
| [[osDie]] |  | [[osForceBreakAllLinks]] |  |
| [[osForceBreakLink]] |  | [[osForceCreateLink]] |  |
| [[osGetInertiaData]] |  | [[osGetInventoryItemKey]] |  |
| [[osGetInventoryName]] |  | [[osGetInventoryNames]] |  |
| [[osGetInventoryItemKeys]] |  | [[osGetInventoryDesc]] |  |
| [[osGetInventoryLastOwner]] |  | [[osGetLinkInventoryName]] |  |
| [[osGetLinkInventoryNames]] |  | [[osGetLinkInventoryItemKey]] |  |
| [[osGetLinkInventoryItemKeys]] |  | [[osGetLinkInventoryKey]] |  |
| [[osGetLinkInventoryDesc]] |  | [[osGetLinkInventory]] |  |
| [[osGetLinkInventoryList]] |  | [[osRemoveLinkInventory]] |  |
| [[osGetLastChangedEventKey]] |  | [[osGetLinkNumber]] |  |
| [[osLinkPrimitiveParams]] |  | [[osPrimitiveParams]] |  |
| [[osGetRezzingObject]] |  | [[osGetSitActiveRage]] |  |
| [[osGetLinkSitActiveRage]] |  | [[osGetSitTargetPos]] |  |
| [[osGetSitTargetRot]] |  | [[osGetStandTarget]] |  |
| [[osGetLinkStandTarget]] |  | [[osLinkParticleSystem]] |  |
| [[osMassageAttachments]] |  | [[osMessageObject]] |  |
| [[osParticleSystem]] |  | [[osSetIntertia]] |  |
| [[osSetIntertiaAsBox]] |  | [[osSetIntertiaAsCylinder]] |  |
| [[osSetIntertiaAsSphere]] |  | [[osSetPrimitiveParams]] |  |
| [[osSetProjectionParams]] |  | [[osSetSitActiveRange]] |  |
| [[osSetStandTarget]] |  | [[osSetLinkStandTarget]] |  |
| [[osTeleportObject]] |  | [[osVolumeDetect]] |  |
| [[osGetPrimCount]] |  | [[osGetSittingAvatarsCount]] |  |

### Prim Drawing / Dynamic Texture
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
 
 
### Notecard
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[osGetNotcard]] |  | [[osGetNotecardLine]] |  |
| [[osGetNumberOfNotecardLines]] |  | [[osMakeNotecard]] |  | 
 
### Sound
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
 
 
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
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  | 

### Grid / Region Information 
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  | 

### Administration
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  | 

### Script
| Function | Description |
| :------: | :---------- |
| [[osResetAllScripts]] |  |

### String Manipulation
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  | 

### Misc
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
 
### Deprecated
| Function | Description | Function | Description |
| :------: | :---------- | :------: | :---------- |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  |
| [[os]] |  | [[os]] |  | 