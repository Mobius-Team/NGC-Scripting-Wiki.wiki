# OS Events

OSSL does not add any events of its own. Every event a script can use in NGC / OpenSimulator is a standard LSL event; see [[LL Events]].

The OpenSimulator wiki's OSSL event status page lists no OSSL events, and the NGC YEngine event list ([`MMRScriptEventCode.cs`](https://github.com/OpenSim-NGC/OpenSim-Tranquillity/blob/main/Source/OpenSim.Region.ScriptEngine.YEngine/MMRScriptEventCode.cs)) contains only LSL events.

OSSL functions report their results through the standard events, for example:

| OSSL function | Event |
| :------: | :---------- |
| [[osRequestURL]], [[osRequestSecureURL]] | [[http_request]] |
| [[osListenRegex]] | [[listen]] |
| [[osMessageObject]] | [[dataserver]] |
| [[osMessageAttachments]] | [[dataserver]] |
| [[osNpcTouch]] | [[touch_start]], [[touch]], [[touch_end]] |
| [[osForceOtherSit]], [[osNpcSit]] | [[changed]] (`CHANGED_LINK`) |

## LSL events not supported by NGC
| Event | Description |
| :------: | :---------- |
| [[final_damage]] | ![Unimplemented](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Unimplemented.png) Not supported by YEngine |
| [[game_control]] | ![Unimplemented](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Unimplemented.png) Not supported by YEngine |
| [[on_damage]] | ![Unimplemented](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Unimplemented.png) Not supported by YEngine |
| [[on_death]] | ![Unimplemented](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Unimplemented.png) Not supported by YEngine |
